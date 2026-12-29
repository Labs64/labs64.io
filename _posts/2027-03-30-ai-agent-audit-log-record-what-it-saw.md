---
layout: post
title: "AI Agent Audit Logs: Record What the Agent Saw, Not Only What It Did"
description: "An action log can't explain a wrong decision made on old data. Record input, policy and action under one correlation ID, with a runnable AuditFlow example."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/agent-audit-context-hero.png
tags:
  - AuditFlow
  - AI Agents
  - Audit Logging
  - Observability
  - ClickHouse
  - Correlation ID
  - labs64-io
sitemap:
  images:
    - url: /img/blog/agent-audit-context-trace.png
      title: "Three audit events that share one correlation ID"
---

A support agent, the software kind, refunds an order that should not have been refunded. You open the audit log and find the entry: `refund.create`, `SUCCESS`, 09:00. So the refund happened. You knew that already.

What you want to know is why. Had the order already been refunded when the agent read it? Did it read an old copy? Did a policy allow it, and which version? The log is silent, because it was built for a world in which a person clicked the button and could be asked about it later.

This post shows a small set of events that answers those questions, and runs it end to end with [AuditFlow](/products/auditflow/), the Labs64.IO audit event router. It is for developers who put agents or other automation in front of real data.

**After reading, you will know:**

- which three moments of an agent decision to record,
- how to tie them together with a correlation ID,
- how to refer to input without copying personal data into the log,
- how to find actions that have no recorded reason.

## Three moments, one ID

An agent's decision has a before, a rule and an after. Record one event for each:

| Event | Question it answers | What to store |
| --- | --- | --- |
| Input | What did the agent see? | Reference, version, hash, time read |
| Policy | Was it allowed, and by what? | Policy name, version, result |
| Action | What did it do? | Action, result, model and prompt version |

All three carry the same **correlation ID**. The [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html){:target="_blank"}{:rel="noopener nofollow"} calls it an interaction identifier: a way to link all events that belong to one interaction. It also asks every log to answer "when, where, who and what". For agents we'd add "based on what".

![One agent decision as three audit events, input, policy and action, joined by the same correlation ID and stored where they can be queried together](/img/blog/agent-audit-context-trace.png "Three events, one correlation ID"){:class="blog-center"}

Why three events and not one big one? Because the process can stop in between. If the agent read the order, passed the policy check and crashed before the refund, two events tell you exactly that. One event at the end would tell you nothing.

## Point to the input, don't copy it

The tempting approach is to log everything the agent read. Then your audit log holds customer addresses, order histories and maybe a password somebody pasted into a ticket, and it keeps them for years.

Store these four things instead:

- **a reference**, such as `orders/ORD-4711`,
- **the version** of the record at that moment,
- **a hash** of the exact text the agent received,
- **the time** it was read.

The version tells you whether the agent worked with old data. The hash lets you check later whether a document you still have is the one the agent saw. This works only if the source system keeps old versions. If it doesn't, store a masked copy in a place with its own access rules and deletion date.

One caution: a hash of a short personal value, such as an email address, can be guessed by trying. Treat it as personal data as well.

## Try it: three events through AuditFlow

You need Docker with Compose v2, Git and Python 3. The stack uses ports 5673, 6379, 8080 to 8082, 8123, 9000 and 15673. It runs from the published images, with authorization switched off, so keep it on your machine:

```bash
git clone --depth 1 --branch 0.1.29 https://github.com/Labs64/labs64.io-auditflow.git
cd labs64.io-auditflow
export AUDITFLOW_VERSION=0.1.29
export COMPOSE_FILE=docker-compose.yml:docker-compose.images.yml
docker compose up -d --wait
```

The next script publishes one decision as a batch of three events. In a real agent you would send each event when it happens. Save it as `trace.py`:

```python
"""Publish one agent decision as three audit events that share a correlation ID."""
import hashlib, json, sys, urllib.request, uuid

URL = "http://localhost:8080/audit/publish/batch"


def digest(text):
    return "sha256:" + hashlib.sha256(text.encode()).hexdigest()


def event(trace, kind, action, status, **details):
    return {"eventId": str(uuid.uuid4()), "correlationId": trace, "tenantId": "demo",
            "eventType": kind, "sourceSystem": "support-agent",
            "extra": {"actionName": action, "actionStatus": status, **details}}


def publish(events):
    request = urllib.request.Request(URL, json.dumps({"events": events}).encode(),
                                     {"Content-Type": "application/json"})
    with urllib.request.urlopen(request, timeout=10) as response:
        return json.load(response)


trace = str(uuid.uuid4())
order = '{"id":"ORD-4711","status":"DELIVERED","total":"49.00"}'   # what the agent read

result = publish([
    event(trace, "agent.input", "order.read", "SUCCESS", inputRef="orders/ORD-4711",
          inputVersion="17", inputHash=digest(order), readAt="2027-03-29T09:00:00Z"),
    event(trace, "agent.policy", "refund.check", "SUCCESS", policy="refund-under-50",
          policyVersion="4", decision="allow"),
    event(trace, "agent.action", "refund.create", "SUCCESS", refundRef="RF-1009",
          model="model-2027-03", promptVersion="12"),
])
print(result["acceptedCount"], "accepted", file=sys.stderr)
print(trace)
```

Run it and keep the correlation ID it prints:

```bash
TRACE=$(python3 trace.py)
sleep 5
```

It should report `3 accepted`. AuditFlow has routed the events to ClickHouse, the analytics database in this stack. Now ask for the whole story:

```bash
docker exec auditflow-clickhouse clickhouse-client -u auditflow --password auditflow -q "
  SELECT event_type, action_name,
         extra['inputVersion'] AS input_version, extra['policyVersion'] AS policy_version
  FROM audit.audit_events FINAL
  WHERE tenant_id = 'demo' AND correlation_id = '$TRACE'
  ORDER BY event_type = 'agent.action', event_type = 'agent.policy'
  FORMAT PrettyCompactMonoBlock"
```

```text
   ┌─event_type───┬─action_name───┬─input_version─┬─policy_version─┐
1. │ agent.input  │ order.read    │ 17            │                │
2. │ agent.policy │ refund.check  │               │ 4              │
3. │ agent.action │ refund.create │               │                │
   └──────────────┴───────────────┴───────────────┴────────────────┘
```

Suppose the order system says that version 18, with the note "already refunded", was saved at 08:58. The agent read version 17 at 09:00. Now you know what happened: the policy was fine and the agent followed it, but it was looking at an old copy. You need to fix a cache, not a prompt.

## Find actions without a reason

The same data answers a tougher question: did anything act without recording why? First publish an action that has no input and no policy event:

```bash
curl -s -X POST http://localhost:8080/audit/publish \
  -H 'Content-Type: application/json' \
  -d '{"tenantId":"demo","correlationId":"no-input-1","eventType":"agent.action",
       "sourceSystem":"support-agent",
       "extra":{"actionName":"refund.create","actionStatus":"SUCCESS"}}'
sleep 5
```

Then look for actions whose other two events are missing:

```bash
docker exec auditflow-clickhouse clickhouse-client -u auditflow --password auditflow -q "
  SELECT correlation_id, groupUniqArray(event_type) AS recorded
  FROM audit.audit_events FINAL
  WHERE tenant_id = 'demo' AND source_system = 'support-agent'
  GROUP BY correlation_id
  HAVING has(recorded, 'agent.action')
     AND NOT hasAll(recorded, ['agent.input', 'agent.policy'])"
```

```text
no-input-1	['agent.action']
```

Run a query like this every day. A result means that a code path skips the policy check, or that somebody forgot to log it. You want to know in either case. Allow for a few minutes of delay, since events of one decision can arrive separately.

When you're done, `docker compose down -v` removes the stack and its data.

## What AuditFlow does here, and what you do

AuditFlow receives events, masks configured fields, routes them and retries delivery. Three things are worth knowing:

- **The keys are yours.** `inputVersion` and `policyVersion` aren't built-in fields. AuditFlow accepts any keys under `extra`, and this pipeline stores them in a map column.
- **Two times are kept.** `eventTime` is when something happened, according to the sender. `timestamp` is when AuditFlow received it. For an agent running on somebody's laptop, that difference matters; an [earlier post](/blog/2026/10/01/auditflow-event-time-policy/) explains it.
- **Retries need a stable `eventId`.** The script creates the ID before sending. Reuse it when you send again, and AuditFlow drops the duplicate within its window of about 24 hours.

It can't record what your agent doesn't tell it. The input event has to come from the code that fetches the data, not from the model. A model that is asked what it read may answer with something plausible.

## Trade-offs

- **More events.** Three per decision instead of one. For actions that change data, that's a good deal. For harmless reads, log less.
- **A trace explains, it doesn't prevent.** The policy check still has to run before the action and be able to refuse it.
- **Logs can be changed too.** Whoever can write to the database can edit history. Limit that access, and keep a copy where the agent's own credentials don't reach.

## Key takeaways

- **An action log says what happened.** To explain it, you need the input and the rule as well.
- **Use one correlation ID** from the first read to the final action.
- **Store reference, version, hash and time,** and leave the content where it belongs.
- **Let code write the input event,** never the model.
- **Search for actions without a reason,** and do it before someone asks.

Start with the one agent action that would be hardest to explain to a customer, and add the input event first.

## Related reading

- [Event time and receipt time in AuditFlow](/blog/2026/10/01/auditflow-event-time-policy/)
- [How AuditFlow pipelines work step by step](/blog/2026/10/16/auditflow-pipeline-steps/)
- [Health check is green, but the service has stopped deciding](/blog/2027/03/16/health-check-green-service-not-deciding/)
