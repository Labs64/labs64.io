---
layout: post
title: "Health Check Is Green, but the Service Has Stopped Deciding"
description: "An authorization gateway can pass every probe while refusing every request. Reproduce it with Docker, then measure decisions as well as uptime."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/healthy-not-deciding-hero.png
tags:
  - Observability
  - Auth Gateway
  - Cerbos
  - Kubernetes
  - Health Checks
  - Monitoring
  - labs64-io
sitemap:
  images:
    - url: /img/blog/healthy-not-deciding-states.png
      title: "The same probe result for a working and a failing gateway"
---

The dashboard is green. All pods are ready, nothing restarts, response times are better than usual. Meanwhile support is writing that nobody can open anything.

Response times are better because the service has stopped doing its job. It is an authorization gateway, the policy engine behind it is gone, and it now answers every question with a quick "no".

This post reproduces that situation with the Labs64.IO [Auth Gateway](/products/auth-gateway/) and shows what to measure so you notice it before your users do. It is for developers and operators of any service whose output is a decision: authorization, fraud checks, feature flags, license checks.

**After reading, you will know:**

- why health checks miss this kind of failure,
- how to reproduce it on your own machine,
- which three numbers show whether a service is still deciding,
- why making the readiness probe stricter isn't always the answer.

## Background: a gateway that asks someone else

The Auth Gateway sits behind the edge proxy. For each request, the proxy asks it one question: may this pass? The gateway finds the matching route and asks a separate policy engine, [Cerbos](https://docs.cerbos.dev){:target="_blank"}{:rel="noopener nofollow"}, for the decision.

If the engine can't be reached, the gateway refuses the request. That is called **failing closed**, and for authorization it is the right default. Letting everyone in because the rule book is missing would be worse.

It has a side effect, though. From the outside, "the policy says no" and "I couldn't ask" look the same: both are a `403`.

## Try it: stop the policy engine

You need Docker with Compose v2, curl, Python 3 and a free port 8091. Create an empty folder with three small files. Run this in **bash**:

```bash
mkdir -p gateway-lab/routes gateway-lab/policies && cd gateway-lab

cat > compose.yaml <<'EOF'
services:
  gateway:
    image: labs64/authgateway-traefik:0.1.12
    ports: ["127.0.0.1:8091:8081"]
    environment: {CERBOS_URL: "http://cerbos:3592", ROUTES_DIR: /routes}
    volumes: ["./routes:/routes:ro"]
  cerbos:
    image: ghcr.io/cerbos/cerbos:0.58.0
    command: ["server"]
    volumes: ["./policies:/policies:ro"]
EOF

cat > routes/shop.yaml <<'EOF'
version: 1
module: shop
basePath: /shop
routes:
  - {method: GET, path: /products, operationId: listProducts, public: true}
  - {method: GET, path: /reports, operationId: listReports, public: true}
EOF

cat > policies/shop.yaml <<'EOF'
apiVersion: api.cerbos.dev/v1
resourcePolicy:
  resource: shop_api
  version: default
  rules:
    - {actions: ["listProducts"], effect: EFFECT_ALLOW, roles: ["*"]}
EOF

docker compose up -d --wait
```

There are two routes, and the policy allows only one of them. Reports are refused on purpose, so we have a real "no" to compare with.

Two helpers play the role of the edge proxy and of the Kubernetes probe:

```bash
ask() { curl -s -o /dev/null -w "%{http_code} " -H "X-Forwarded-Method: GET" \
  -H "X-Forwarded-Uri: $1" http://localhost:8091/auth; }
health() { curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8091/health/ready; }
```

Ask three questions and check the probe. Then stop the policy engine and do it again:

```bash
ask /shop/products; ask /shop/products; ask /shop/reports; health
docker compose stop cerbos
ask /shop/products; ask /shop/products; ask /shop/reports; health
```

```text
200 200 403 200
403 403 403 200
```

The last number in each line is the readiness probe. It says `200` both times. In the second line the gateway is refusing everything, including the product list that everyone may see, and it still reports that it is ready.

![Two states of the gateway. With the policy engine running, products are allowed, reports are denied and readiness is 200. With the engine stopped, both are refused with 403 and readiness is still 200](/img/blog/healthy-not-deciding-states.png "Same probe result, different service"){:class="blog-center"}

## Why the probes say yes

They answer the question they were asked. Our readiness check reports whether the gateway has loaded its routes, and it has.

Checking the policy engine there as well sounds like the obvious fix. Think it through first. All replicas talk to the same engine. When it goes away, all of them turn unready at the same moment, and [Kubernetes removes](https://kubernetes.io/docs/concepts/workloads/pods/probes/){:target="_blank"}{:rel="noopener nofollow"} every one of them from the service. You have swapped a clear log entry for "no endpoints available", and a two-second hiccup of the engine becomes an outage of the gateway.

There are cases for it, such as an engine that runs beside each replica, where other replicas can take over. For a shared dependency, we prefer to keep the probe simple and to watch the decisions.

## Count decisions

Google's book on site reliability lists errors among its [four golden signals](https://sre.google/sre-book/monitoring-distributed-systems/){:target="_blank"}{:rel="noopener nofollow"} and includes *implicit* ones: a response that succeeds and carries the wrong content. A refusal that nobody decided belongs in that family.

So give it a name. A decision service has three outcomes:

| Outcome | Meaning | In the gateway's log |
| --- | --- | --- |
| Allow | The policy said yes | `decision=allow` |
| Deny | The policy said no | `decision=deny` |
| Error | Nobody was asked | `decision=error` |

The Auth Gateway writes one line for each decision, for example (shortened):

```text
WARNING authz outcome=enforced-deny kind=shop_api action=listProducts decision=error
```

`outcome` is what happened to the request, and `decision` is why. That second field is the one to count. This script does it, using only the Python standard library. Save it as `decisions.py`:

```python
"""Read gateway log lines on stdin and report what was decided."""
import collections, re, sys

seen = collections.Counter(re.findall(r"authz outcome=\S+ .*?decision=(allow|deny|error)", sys.stdin.read()))
total = sum(seen.values())
decided = seen["allow"] + seen["deny"]
print(dict(seen))
print(f"decided {decided} of {total}" + (f" ({decided / total:.0%})" if total else ""))
if not total:
    print("ALERT: no decisions at all")
elif seen["error"] / total > 0.01:
    print("ALERT: the gateway is answering without deciding")
```

Feed it the log of our experiment:

```bash
docker compose logs --no-log-prefix gateway | python3 decisions.py
```

```text
{'allow': 2, 'deny': 1, 'error': 3}
decided 3 of 6 (50%)
ALERT: the gateway is answering without deciding
```

When you're done, remove everything with `docker compose down`.

In production, let your log or metrics system do the counting. The gateway has no ready-made decision counter today, so the log line is the source. In a service of your own, add a counter with the outcome as its label right where the decision is made.

## Three numbers to watch

1. **Decided share.** Allow plus deny, divided by all answers. It should sit close to 100%. The script alerts below 99%; choose your own limit.
2. **Number of decisions.** Zero decisions during business hours is an incident too, and a percentage won't show it, because zero of zero looks fine.
3. **Allow rate against its usual value.** If 95% of requests are normally allowed and today it's 40%, someone may have deployed a broken policy. The engine is up and deciding, and still wrong.

The third one catches what the first two can't. It needs a baseline, so start collecting now.

## Trade-offs

- **`403` or `503`?** Our gateway answers `403` in both cases, so a caller can't tell a refusal from an outage and won't know that a retry makes sense. Answering `503` when nobody decided would be more honest to clients. If you design a new service, consider it from the start.
- **A cache hides the problem for a while.** The gateway can reuse decisions for a few seconds; this is off by default. It bridges a short outage, and it delays both your alert and any policy change.
- **Small numbers are noisy.** One error in three requests at night is 33%. Ask for a minimum number of requests before you page someone.

## Apply it to your own service

1. Find the place where your code returns a decision, and list every path that leads there.
2. Mark the paths where nobody really decided: timeouts, defaults, fallbacks.
3. Count them separately.
4. Stop the dependency in a test environment and see which alert fires. If none does, you've found your next task.

## Key takeaways

- **Healthy means the process can answer.** It doesn't mean the answer was decided.
- **Failing closed is right for authorization,** and it makes an outage look like a wave of refusals.
- **Give "couldn't decide" its own name** in logs, metrics and, if you can, status codes.
- **Watch the share, the count and the usual rate.** Each one catches something different.
- **Don't tie readiness to a shared dependency** without thinking about all replicas failing together.

## Related reading

- [FastAPI: why a plain `def` keeps health checks alive](/blog/2026/09/17/fastapi-sync-def-keeps-health-checks-alive/)
- [Traefik ForwardAuth and the Authorization header](/blog/2026/12/06/traefik-forwardauth-strip-authorization/)
- [Auth Gateway on GitHub](https://github.com/Labs64/labs64.io-authgateway){:target="_blank"}{:rel="noopener nofollow"}
