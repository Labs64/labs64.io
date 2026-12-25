---
layout: post
title: "Idempotency Keys for Payments: A Timeout Is Not Permission to Run It Again"
description: "What should an API do with a retry when the first request started but never answered? Return 'outcome unknown'. State machine, Lua, a crash demo and a client."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/idempotency-outcome-unknown-hero.png
tags:
  - Payment Gateway
  - Idempotency
  - Redis
  - API Design
  - Reliability
  - labs64-io
  - development-diary
  - engineering
sitemap:
  images:
    - url: /img/blog/idempotency-outcome-unknown-states.png
      title: "Idempotency key states, including outcome unknown"
    - url: /img/blog/idempotency-outcome-unknown-crash.png
      title: "A retry after a gateway crash"
    - url: /img/blog/idempotency-outcome-unknown-client.png
      title: "What a client does with each answer"
queue: hermes
lobsters: true
timestamp: 2026-12-25T07:30:00+01:00
---

A client sends a payment request and the connection drops. Did the charge happen? An `Idempotency-Key` is supposed to make the retry safe, but there is an awkward case: the first request **started**, then never saved a response. Treat its expired lock as free, and the retry may repeat a side effect that already happened.

In the [Labs64.IO Payment Gateway](/products/payment-gateway/) we changed that rule. Once execution has started, silence means **unknown**, not **not done**. This post is for developers who design or call APIs where a request must not run twice.

**After reading, you will know:**

- why a timeout cannot tell you whether a payment ran,
- how two states, "reserved" and "executing", separate safe retries from risky ones,
- what a client should do with each answer,
- how to reproduce the crash case on your own machine.

## The gap in the usual recipe

The usual recipe is short. The client sends a unique key; the server stores the key with the response; a repeat gets the stored response. The [IETF `Idempotency-Key` draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/){:target="_blank"}{:rel="noopener nofollow"} (version 09, still a draft) describes the header, a `409` for a retry while the original is running, and a `422` for a reused key with a different payload. It does not say what to do when the original request **died**.

It is a hard question because the key, your database and the payment provider do not share a transaction. The [AWS Builders' Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/){:target="_blank"}{:rel="noopener nofollow"} recommends recording the idempotency token atomically with the change it protects. That works inside one database. A call to a payment provider cannot be part of that transaction, so a process can stop after the money moved and before anything was written down.

Our [earlier post on the Redis implementation](/blog/2026/06/07/why-we-moved-payment-idempotency-from-postgresql-to-redis/) let a retry take over a request that had been silent for five minutes. An owner token stopped the old request from overwriting the new result. It could not undo what the old request had already done. That is the rule we replaced.

## Two kinds of unfinished request

The key idea is to record whether the endpoint was only reserved or had actually begun.

A new key is stored in Redis as `RESERVED`. It moves to `EXECUTING` just before the controller method runs. From there the two states age very differently:

![Idempotency key states: a new key is RESERVED, becomes EXECUTING before the controller runs and COMPLETED when the response is saved; an EXECUTING key that stays silent becomes OUTCOME_UNKNOWN](/img/blog/idempotency-outcome-unknown-states.png "Idempotency key states"){:class="blog-center"}

- A stale `RESERVED` record is handed to the new request, because nothing ran.
- A stale `EXECUTING` record is **never** taken over. It becomes `OUTCOME_UNKNOWN`.

One Lua script makes that decision atomically. This is the end of it:

```lua
if status == 'OUTCOME_UNKNOWN' then
    return {'OUTCOME_UNKNOWN'}
end

-- Expiry is not evidence that endpoint execution did not have side effects.
-- Legacy PROCESSING records are treated conservatively during upgrades.
if now - startedAt >= tonumber(ARGV[4]) then
    redis.call('HSET', KEYS[1], 'status', 'OUTCOME_UNKNOWN')
    return {'OUTCOME_UNKNOWN'}
end

return {'PROCESSING'}
```

"Stale" means older than the processing timeout, five minutes by default. If the slow original finishes after all, it can still save its response, as long as it owns the record. Later repeats then get the real answer.

## Draw the line after validation

A request rejected for bad input should not burn its key, so the "started" marker has to sit as close to your business code as possible.

In the gateway, an aspect validates the controller arguments first, and only then flips the state:

```java
if (!violations.isEmpty()) {
    throw new ConstraintViolationException(violations);
}

idempotencyService.beginExecution(idempotencyContext);
request.setAttribute(EXECUTING_ATTRIBUTE, true);
final Object result = invocation.proceed();
```

`beginExecution` succeeds only if the record is still `RESERVED` with the same request hash and owner token. A request that lost its reservation stops before it reaches the controller. Both excerpts are from [pull request #123](https://github.com/Labs64/labs64.io-payment-gateway/pull/123){:target="_blank"}{:rel="noopener nofollow"}.

**Applying this yourself:** find the last line that is guaranteed to be free of side effects, and persist your "started" marker there.

## Try it: crash the gateway mid-payment

You can produce `OUTCOME_UNKNOWN` on purpose. The published Docker image runs with a built-in test provider, so you need no payment account. The plan: freeze the database so a payment hangs in the middle of execution, kill the gateway, then retry.

![Sequence: the client pays with a key, the gateway marks it EXECUTING and is killed before saving a response; the retry gets 409 IDEMPOTENCY_OUTCOME_UNKNOWN, the client checks the transactions, finds none, and starts a new attempt](/img/blog/idempotency-outcome-unknown-crash.png "A retry after a crash"){:class="blog-center"}

You need Docker with Compose v2, Git, curl and a free port 8080. Run the blocks in one **bash** shell. First start the stack, with the processing timeout cut to 10 seconds:

```bash
git clone --depth 1 --branch 0.0.28 https://github.com/Labs64/labs64.io-payment-gateway.git
cd labs64.io-payment-gateway

cat > timeout.yml <<'EOF'
services:
  payment-gateway:
    environment:
      IDEMPOTENCY_PROCESSING_TIMEOUT: PT10S
EOF
export PAYMENT_GATEWAY_VERSION=0.0.28
export COMPOSE_FILE=docker-compose.images.yml:timeout.yml
docker compose up -d --wait
```

Next, define a few helpers and enable the test provider. The `X-Auth-*` headers stand in for the ones an Auth Gateway adds; this evaluation stack has authorization switched off, so keep it on your machine.

```bash
api() { curl -s -H "X-Auth-User: demo" -H "X-Auth-Tenant: demo" -H "X-Request-ID: demo" \
  -H "X-Auth-Scopes: payment-provider:write,payment:write,payment:pay,payment-transaction:read" \
  -H "Content-Type: application/json" "$@"; }
id() { grep -o '"id":"[^"]*"' | head -1 | cut -d'"' -f4; }
short() { grep -oE '"(code|status)":"[A-Z_]+"|"totalItems":[0-9]+|HTTP [0-9]+' | tr '\n' ' '; echo; }
pay() { api -m 30 -w ' HTTP %{http_code}' -X POST "localhost:8080/payments/$1/pay" \
  -H "Idempotency-Key: $2" | short; }

PROVIDER=$(api -X POST localhost:8080/payment-providers -d '{"provider":"noop","active":true}' | id)
new_payment() {
  api -X POST localhost:8080/payments -d '{
    "paymentProviderId": "'$PROVIDER'",
    "purchaseOrder": {"currency":"USD","netAmount":3000,"taxAmount":0,"grossAmount":3000,
      "items":[{"name":"Widget Pro","sku":"WIDGET-PRO","price":3000,"quantity":1}]},
    "billingInfo": {"firstName":"Jane","lastName":"Doe","email":"jane.doe@example.com",
      "country":"US","city":"San Francisco","address1":"123 Market St","postalCode":"94105"}
  }' | id
}
```

Start with the everyday cases:

```bash
P1=$(new_payment); P2=$(new_payment)
pay $P1 order-1001   # first request
pay $P1 order-1001   # repeat: the saved response
pay $P2 order-1001   # same key, different request
```

```text
"status":"CLOSED" "status":"SUCCESS" "code":"COMPLETED" HTTP 200
"status":"CLOSED" "status":"SUCCESS" "code":"COMPLETED" HTTP 200
"code":"IDEMPOTENCY_CONFLICT" HTTP 409
```

Now the crash:

```bash
P3=$(new_payment)
docker compose pause postgres              # the payment will hang mid-execution
pay $P3 order-1002 &                       # send it in the background
sleep 3
docker compose kill payment-gateway        # the process dies, no response is saved
wait
docker compose unpause postgres
until docker compose exec -T postgres pg_isready -q; do sleep 1; done; sleep 6
docker compose up -d --wait payment-gateway
sleep 10

pay $P3 order-1002                                            # retry, same key
api "localhost:8080/payment-transactions?paymentId=$P3" | short
```

```text
HTTP 000
"code":"IDEMPOTENCY_OUTCOME_UNKNOWN" HTTP 409
"totalItems":0
```

`HTTP 000` is the background request: it never got an answer.

The gateway did not run the payment again. It asked you to look. Here the transaction list is empty, and the gateway commits a transaction *before* it calls a provider, so nothing was charged. Starting a new attempt with a new key is safe:

```bash
pay $P3 order-1002-attempt-2
api "localhost:8080/payment-transactions?paymentId=$P3" | short
```

```text
"status":"CLOSED" "status":"SUCCESS" "code":"COMPLETED" HTTP 200
"totalItems":1 "status":"SUCCESS" "code":"COMPLETED"
```

Keep the stack running for the next section.

## What a client should do

Retry logic often knows only success and failure. Payments need a third answer.

![Client decisions: no response or a request still running means retry with the same key; outcome unknown means check the transactions first; only a confirmed absence of a charge allows a new key](/img/blog/idempotency-outcome-unknown-client.png "What a client does with each answer"){:class="blog-center"}

| You receive | It means | Do this |
| --- | --- | --- |
| `200` | Done; read the transaction status | `SUCCESS`: finished. `PENDING`: wait, do not pay again |
| No response, or `502`–`504` without an error code | You cannot tell | Retry with the **same** key |
| `409 CONFLICT` | Often: the original is still running | Wait, retry with the same key, give up after a few tries |
| `409 IDEMPOTENCY_CONFLICT` | Same key, different request | Fix your code; do not retry |
| `409 IDEMPOTENCY_OUTCOME_UNKNOWN` | It may have run | Check the transactions before anything else |

Here is that table as a small client, using only the Python standard library. Save it as `pay.py`:

```python
#!/usr/bin/env python3
"""One-time payments. Usage: python3 pay.py PAYMENT_ID IDEMPOTENCY_KEY"""
import http.client, json, sys, time, urllib.error, urllib.request

BASE = "http://localhost:8080"
HEADERS = {"X-Auth-User": "demo", "X-Auth-Tenant": "demo", "X-Request-ID": "demo",
           "X-Auth-Scopes": "payment:pay,payment-transaction:read"}

def call(method, path, extra={}):
    req = urllib.request.Request(BASE + path, method=method, headers={**HEADERS, **extra})
    try:
        with urllib.request.urlopen(req, timeout=30) as res:
            return res.status, json.load(res)
    except urllib.error.HTTPError as err:
        try:
            return err.code, json.load(err)
        except ValueError:
            return err.code, {}
    except (OSError, http.client.HTTPException, ValueError):
        return None, {}                       # no usable answer

def pay(payment_id, key):
    code = None
    for attempt in range(5):
        status, body = call("POST", f"/payments/{payment_id}/pay", {"Idempotency-Key": key})
        code = body.get("code")
        if status == 200:
            return "answer: " + body["paymentTransaction"]["status"]
        if code == "IDEMPOTENCY_CONFLICT":
            return "bug: this key belongs to a different request"
        if status in (400, 401, 403, 404, 415):
            return f"fix the request: HTTP {status} {code}"
        no_answer = status is None or (status in (502, 503, 504) and not code)
        if not (no_answer or code == "CONFLICT"):
            break                             # retrying the same key will not help
        time.sleep(2 ** attempt)
    return reconcile(payment_id, code)

def reconcile(payment_id, code):
    status, body = call("GET", f"/payment-transactions?paymentId={payment_id}")
    if status != 200:
        return "unknown: cannot check, so do not start a new attempt"
    found = {t["status"] for t in body["items"]}
    if "SUCCESS" in found:
        return "paid: do not pay again"
    if "PENDING" in found or code != "IDEMPOTENCY_OUTCOME_UNKNOWN":
        return "unresolved: check again later or ask an operator"
    return "not charged: a new attempt with a new key is safe"

if __name__ == "__main__":
    print(pay(*sys.argv[1:3]))
```

Run it against the key that crashed, then against the one that completed:

```bash
python3 pay.py $P3 order-1002
python3 pay.py $P3 order-1002-attempt-2
```

```text
paid: do not pay again
answer: SUCCESS
```

The first line matters. The old key still answers "unknown", but the client looks at the transactions, sees the later success, and does not pay again. When you are done, remove the stack with `docker compose down -v`.

Two habits make this work in production. Generate the key **before** the first attempt and store it with your order, so that a restarted client reuses it. And keep one key per business attempt, not one per HTTP call.

## Run the state machine alone

To study only the Redis logic, run the real scripts against a throwaway Valkey, with a 2-second timeout:

```bash
docker run --rm -d --name idem valkey/valkey:9.1-alpine
sleep 2
B=https://raw.githubusercontent.com/Labs64/labs64.io-payment-gateway/0.0.28/payment-gateway-be/src/main/resources/redis/idempotency
START="$(curl -fsS $B/start-or-replay.lua)"
BEGIN="$(curl -fsS $B/begin-execution.lua)"

# arguments: request-hash, owner-token, record TTL ms, processing timeout ms
start() { docker exec idem valkey-cli EVAL "$START" 1 demo:order-1 "$1" "$2" 10800000 2000; }

start hash-a token-1     # STARTED: key reserved
docker exec idem valkey-cli EVAL "$BEGIN" 1 demo:order-1 hash-a token-1   # 1: executing
start hash-a token-2     # PROCESSING: original still within its timeout
start hash-b token-3     # CONFLICT: same key, different request
sleep 3                  # the original never completes
start hash-a token-4     # OUTCOME_UNKNOWN: not executed again

docker stop idem
```

Run it again without the `BEGIN` line and the last call returns `STARTED`: a reservation that never ran is safe to reclaim.

## Limits and trade-offs

"Unknown" moves work to the client or an operator. That is the price of not guessing. Know the edges too:

- **The protection has a time limit.** Records live in Redis for three hours by default. An expired or lost record is treated as new, so settle unknown outcomes before then. Stripe documents the [same behaviour](https://docs.stripe.com/api/idempotent_requests){:target="_blank"}{:rel="noopener nofollow"} for its keys, which it can remove after 24 hours.
- **Redis is on the write path.** If it is unavailable, a request with a key does not start. If it fails after execution, check the payment outcome.
- **Silent is not the same as dead.** A very slow original can still finish after a retry was told "unknown". The gateway also refuses a second `/pay` while a provider call is in flight (a five-minute lease by default).
- **Errors are replayed too.** An error raised after execution started, even a `500`, is saved and returned again for that key.
- **The key is not the only guard.** For one-time payments, another `/pay` call reuses the active transaction. The HTTP key and the payment rule are separate layers.
- **Not the draft to the letter.** The gateway answers a reused key with `409` and `IDEMPOTENCY_CONFLICT`, where the draft suggests `422`. Branch on the error code.
- **Upgrade with a stop.** The new states are not safe for a mixed-version rolling deployment. Pause payment traffic, drain requests, stop the old replicas, then start the new ones.

## Key takeaways

- **A timeout says nothing about the side effect.** Treat it as a question, not a failure.
- **Separate "reserved" from "executing".** Only the first is safe to take over automatically.
- **Set the marker after validation,** as late as you can while still before the side effect.
- **Give "unknown" its own error code,** so clients can stop, check, then decide.
- **Test the crash,** not only the happy replay.

## Related reading

- [Payment idempotency keys in Redis: two Lua scripts](/blog/2026/06/07/why-we-moved-payment-idempotency-from-postgresql-to-redis/)
- [One API for several payment providers](/blog/2027/02/08/multi-psp-payment-routing/)
- [Payment state policy and provider outcomes](/blog/2026/07/20/payment-state-policy-provider-outcomes/)
- [Payment Gateway documentation](/docs/modules/payment-gateway/)
