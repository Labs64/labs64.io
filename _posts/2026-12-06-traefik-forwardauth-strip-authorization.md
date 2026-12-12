---
layout: post
title: "Traefik forwardAuth: remove the Authorization header"
description: "Traefik forwardAuth still sends the bearer token to your backend. Remove the Authorization header with a chain middleware. Runnable demo, tested on Traefik 3.8.2."
author:
  name: Labs64.IO Ecosystem
  url: https://labs64.io
image:
  url: /img/blog/forwardauth-strip-hero.png
tags:
  - Traefik
  - ForwardAuth
  - Kubernetes Gateway API
  - Authentication
  - JWT
  - Auth Gateway
  - Security
sitemap:
  images:
    - /img/blog/forwardauth-strip-before-after.png
    - /img/blog/forwardauth-strip-sequence.png
    - /img/blog/forwardauth-strip-placement.png
---

You put Traefik `forwardAuth` in front of a service. The auth server checks the bearer token, and only valid requests get through. So what does your service receive? The identity headers you asked Traefik to copy, **and the caller's `Authorization` header, token included**.

**The short answer:** `forwardAuth` on its own does not remove the header. Put `forwardAuth` and a `headers` middleware that sets `Authorization: ""` into one `chain` middleware, in that order. Traefik authenticates first and deletes the header second.

This post shows the fix on a small cluster you can run yourself, compares the other places you might try to remove the header, and shows how the [Labs64.IO Helm charts](https://github.com/Labs64/labs64.io-helm-charts){:target="_blank"}{:rel="noopener nofollow"} apply and test it. It is written for platform engineers, chart authors and security reviewers who run Traefik with the Kubernetes Gateway API. We ran the demo and every variant in December 2026 on Traefik v3.8.2.

## Key takeaways

- **Authentication is not removal.** A request that passes `forwardAuth` can still carry its token.
- **Order is the fix.** Check first and delete second, bundled in one `chain`.
- **One native header filter per rule.** If it already runs before authentication, it cannot also clean up afterwards.
- **Ask the backend.** Test what it received, with a positive control.
- **Test filter order on your own controller.** We had described it too broadly until we measured it.

## Background: authenticate at the edge, pass on identity

[`forwardAuth`](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/middlewares/forwardauth/){:target="_blank"}{:rel="noopener nofollow"} hands the access decision to another service. A 2XX answer lets the request continue. Any other answer goes back to the client. The `authResponseHeaders` option copies chosen headers from the auth response onto the forwarded request.

In the Labs64.IO Ecosystem, the [Auth Gateway](/products/auth-gateway/) is that auth service. It verifies the token, applies the access policy and answers with `X-Auth-User`, `X-Auth-Scopes`, `X-Auth-Tenant` and `X-Request-ID`. Modules read those headers instead of parsing tokens, as described in [Verify once at the edge](/blog/2026/02/25/trusted-header-contract/). The design rule is that **a module never sees the caller's JWT**. A service that never receives a token cannot log it, leak it or replay it.

## The problem: the token went all the way through

`forwardAuth` reads the `Authorization` header to make its decision, and in the usual configuration it leaves that header on the request. Listing identity headers in `authResponseHeaders` changes those headers only.

![Two request paths compared. With forwardAuth alone the backend receives both Authorization and X-Auth-User. With a removal step after forwardAuth it receives only X-Auth-User](/img/blog/forwardauth-strip-before-after.png "What the backend receives, before and after"){:class="blog-center"}

We [found this with a live request](https://github.com/Labs64/labs64.io-helm-charts/pull/145){:target="_blank"}{:rel="noopener nofollow"} through a local cluster: the full bearer token arrived at the module. No module read the header, so nothing failed. That is why this kind of gap is easy to miss. Every request succeeds, and nothing tells you what a backend was handed.

## The solution: authenticate, then delete

![Sequence diagram: the client sends Authorization to Traefik; inside a chain, Traefik asks the auth service, receives identity headers and deletes Authorization; the backend gets only the identity headers](/img/blog/forwardauth-strip-sequence.png "forwardAuth first, then remove Authorization"){:class="blog-center"}

### Step 1: reproduce it on a throwaway cluster

You need Docker, [`k3d`](https://k3d.io/){:target="_blank"}{:rel="noopener nofollow"}, `kubectl`, `helm` and `curl`. We used k3d v5.9.0, Traefik chart 43.2.0 running Traefik v3.8.2, Gateway API v1.7.0 and k3s v1.37.3. Note that `k3d cluster create` switches your current `kubectl` context to the new cluster. The chart bundles Traefik v3.8.1, so choosing v3.8.2 makes Helm warn about a non-standard image tag; that is expected here.

```bash
k3d cluster create fa-demo --image rancher/k3s:v1.37.3-k3s1 \
  --k3s-arg "--disable=traefik@server:0"
kubectl apply --server-side \
  -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml

cat > traefik-values.yaml <<'EOF'
providers:
  kubernetesGateway:
    enabled: true
gateway:
  listeners:
    web:
      port: 8000
      protocol: HTTP
      namespacePolicy:
        from: All
EOF

helm install traefik traefik --repo https://traefik.github.io/charts \
  --version 43.2.0 --set image.tag=v3.8.2 \
  -n traefik --create-namespace -f traefik-values.yaml --wait
```

The demo needs an auth service and a backend. One short Python program, standard library only, plays both: `/auth` accepts a single hard-coded token, and every other path prints the headers it received. That is enough to watch headers move. Never deploy it as real authentication.

Save this as `demo.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo
data:
  server.py: |
    # Demo only: a stand-in for your auth service and your backend.
    from http.server import BaseHTTPRequestHandler, HTTPServer

    class Handler(BaseHTTPRequestHandler):
        def do_GET(self):
            if self.path == "/auth":  # a real service verifies a signed token
                ok = self.headers.get("Authorization") == "Bearer demo-token"
                self.send_response(200 if ok else 401)
                if ok:
                    self.send_header("X-Auth-User", "alice")
                self.end_headers()
                return
            self.send_response(200)  # backend: print every header received
            self.end_headers()
            self.wfile.write(str(self.headers).encode())

    HTTPServer(("", 8080), Handler).serve_forever()
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth
spec:
  selector:
    matchLabels: {app: auth}
  template:
    metadata:
      labels: {app: auth}
    spec:
      containers:
        - name: server
          image: python:3.15.3-alpine3.25
          command: ["python", "/demo/server.py"]
          volumeMounts: [{name: demo, mountPath: /demo}]
      volumes:
        - name: demo
          configMap: {name: demo}
---
apiVersion: v1
kind: Service
metadata:
  name: auth
spec:
  selector: {app: auth}
  ports: [{port: 8080}]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  selector:
    matchLabels: {app: backend}
  template:
    metadata:
      labels: {app: backend}
    spec:
      containers:
        - name: server
          image: python:3.15.3-alpine3.25
          command: ["python", "/demo/server.py"]
          volumeMounts: [{name: demo, mountPath: /demo}]
      volumes:
        - name: demo
          configMap: {name: demo}
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector: {app: backend}
  ports: [{port: 8080}]
```

### Step 2: add three middlewares

Save this as `middlewares.yaml`:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: forwardauth
spec:
  forwardAuth:
    address: http://auth.default.svc.cluster.local:8080/auth
    authResponseHeaders:
      - X-Auth-User
---
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-authorization
spec:
  headers:
    customRequestHeaders:
      Authorization: ""   # an empty value deletes the header
---
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: auth
spec:
  chain:
    middlewares:
      - name: forwardauth           # 1. needs the token to decide
      - name: strip-authorization   # 2. removes it afterwards
```

An empty string is Traefik's documented way to [remove a header](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/middlewares/headers/){:target="_blank"}{:rel="noopener nofollow"}. The backend does not receive a blank `Authorization`; it receives no such header at all. A [`chain`](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/middlewares/chain/){:target="_blank"}{:rel="noopener nofollow"} combines several middlewares under one name, and the order of its list matters. When we swapped the two entries, a valid token got `401`, because the header was gone before the auth service could read it.

### Step 3: compare before and after

Save this as `route.yaml`. It references `forwardauth` only, which is the leaking setup:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend
spec:
  parentRefs:
    - name: traefik-gateway
      namespace: traefik
  rules:
    - filters:
        - type: ExtensionRef
          extensionRef:
            group: traefik.io
            kind: Middleware
            name: forwardauth
      backendRefs:
        - name: backend
          port: 8080
```

Apply everything and wait for the two deployments:

```bash
kubectl apply -f demo.yaml -f middlewares.yaml -f route.yaml
kubectl rollout status deploy/auth
kubectl rollout status deploy/backend
```

In a second terminal, open a port-forward and leave it running:

```bash
kubectl -n traefik port-forward svc/traefik 8000:80
```

Back in the first terminal, send a request with the token:

```bash
curl -s -H 'Authorization: Bearer demo-token' http://localhost:8000/ \
  | grep -E '^(Authorization|X-Auth-User)'
```

The backend has both headers:

```text
Authorization: Bearer demo-token
X-Auth-User: alice
```

Now point the route at the chain and send the same request again:

```bash
kubectl patch httproute backend --type=json \
  -p '[{"op":"replace","path":"/spec/rules/0/filters/0/extensionRef/name","value":"auth"}]'
sleep 3
curl -s -H 'Authorization: Bearer demo-token' http://localhost:8000/ \
  | grep -E '^(Authorization|X-Auth-User)'
```

Only the identity is left:

```text
X-Auth-User: alice
```

A request without the token is still rejected:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/
```

```text
401
```

## A one-middleware alternative: `authResponseHeaders`

There is a second way. Add `Authorization` to the list of headers Traefik copies from the auth response, and make sure your auth service does not return that header. Save this as `forwardauth-drop.yaml`:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: forwardauth-drop
spec:
  forwardAuth:
    address: http://auth.default.svc.cluster.local:8080/auth
    authResponseHeaders:
      - X-Auth-User
      - Authorization   # not in the auth response, so it is removed
```

```bash
kubectl apply -f forwardauth-drop.yaml
kubectl patch httproute backend --type=json \
  -p '[{"op":"replace","path":"/spec/rules/0/filters/0/extensionRef/name","value":"forwardauth-drop"}]'
sleep 3
curl -s -H 'Authorization: Bearer demo-token' http://localhost:8000/ \
  | grep -E '^(Authorization|X-Auth-User)'
```

The result is the same single `X-Auth-User` line. When you are done with the demo, run `k3d cluster delete fa-demo`.

Why does it work? For every listed header, Traefik [first deletes it from the request and then copies it from the auth response, if the response has it](https://github.com/traefik/traefik/blob/v3.8.2/pkg/middlewares/auth/forward.go#L342-L348){:target="_blank"}{:rel="noopener nofollow"}. The documentation describes the option as copying headers and replacing conflicting ones; we did not find the removal of a missing header spelled out there.

| Question | `chain` with a `headers` step | `Authorization` in `authResponseHeaders` |
|---|---|---|
| How many middlewares? | Three | One |
| Can a reader see the removal? | Yes, it has its own step | Only if you comment it |
| What if the auth service returns `Authorization`? | It is still removed | The returned value reaches the backend |
| Where is the behaviour described? | In the Traefik documentation | In the source code; we also tested it |

**Use the chain by default.** It says what it does, and a change in the auth service cannot switch it off. Use the second form when your auth service is meant to *replace* the caller's token with another one.

## Why not a Gateway API header filter?

The Gateway API can remove request headers natively, with `RequestHeaderModifier` and `remove: [Authorization]`. It needs no vendor resource, so it is a natural first attempt. It can work, but where you place it decides everything. Here is what we measured, on both Traefik versions:

| Route filters, in order | Result | Why |
|---|---|---|
| `forwardAuth` only | 200, token and identity | Nothing removes the token |
| Remove `Authorization`, then `forwardAuth` | **401** | The auth service never sees the token |
| `forwardAuth`, then remove `Authorization` | 200, identity only | Removed after the check |
| `forwardAuth`, then the `headers` middleware | 200, identity only | Same order, Traefik resource |
| The `chain` | 200, identity only | Same order, one reference |
| `forwardAuth`, then remove `Authorization` and `X-Auth-User` | 200, **neither** | The identity is erased too |

**Filter order follows the list.** Traefik [builds the middleware list in the order the route declares its filters](https://github.com/traefik/traefik/blob/v3.8.2/pkg/provider/kubernetes/gateway/httproute.go){:target="_blank"}{:rel="noopener nofollow"}, native filters and `ExtensionRef` alike. The Gateway API specification only says implementations *should* keep that order wherever possible, so test this on your own controller.

**Each rule gets one `RequestHeaderModifier`.** The API server refuses a second one:

```text
spec.rules[0].filters: Invalid value: RequestHeaderModifier filter cannot be repeated
```

That limit is what ruled the native filter out for us. Every Labs64.IO module route already uses its one `RequestHeaderModifier` to remove `X-Auth-User`, `X-Auth-Scopes` and `X-Auth-Tenant` sent by a client, so nobody can claim an identity. It has to run before authentication.

![Three placements compared: adding Authorization to the native filter before forwardAuth returns 401, moving that filter after forwardAuth erases the identity headers, and a chain after forwardAuth delivers identity without the token](/img/blog/forwardauth-strip-placement.png "Where to remove the Authorization header"){:class="blog-center"}

**Setting an empty value is not an option either.** The API server rejects `set` with `value: ""` because the value needs at least one character. In a Gateway API filter, use `remove`. The empty string belongs to Traefik's `headers` middleware.

If your route has no other header filter, a native `remove` listed *after* the `forwardAuth` reference is a valid, portable choice. A chain has one extra benefit: the removal travels with authentication, so a route that references it cannot get one without the other.

A correction to our own record: our [Gateway API migration post](/blog/2025/12/14/gateway-api-traefik-migration/) and a comment in the chart say that native filters run before the `ExtensionRef` authentication call. That is true for our routes, where the native filter is listed first. It is not a general rule. On the version we tested, the position in the list decides.

## How the Labs64.IO chart does it

Module routes that are not public already referenced one shared middleware, `authgateway-auth`. [Pull request #145](https://github.com/Labs64/labs64.io-helm-charts/pull/145){:target="_blank"}{:rel="noopener nofollow"} turned it into a chain, and the former `forwardAuth` definition moved to `authgateway-forwardauth`. Here are the chain and the removal, with labels and comments trimmed:

{% raw %}
```yaml
# charts/authgateway/templates/middlewares.yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: {{ include "chart-libs.fullname" . }}-auth
spec:
  chain:
    middlewares:
      - name: {{ include "chart-libs.fullname" . }}-forwardauth
      - name: {{ include "chart-libs.fullname" . }}-strip-authorization
---
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: {{ include "chart-libs.fullname" . }}-strip-authorization
spec:
  headers:
    customRequestHeaders:
      # An empty value deletes the header before the request reaches the module.
      Authorization: ""
```
{% endraw %}

The name `authgateway-auth` stayed the same, so no module chart had to change.

### Pin the order with a rendering test

A later refactor could reorder or drop a link in the chain, and requests would keep succeeding. A test in the chart repository [renders the chart with Helm and checks the objects](https://github.com/Labs64/labs64.io-helm-charts/blob/master/scripts/test_authgateway_strip_authorization.py){:target="_blank"}{:rel="noopener nofollow"}. These are its three checks:

```python
def test_auth_is_a_chain_that_runs_forwardauth_before_the_removal(middlewares):
    chain = middlewares["authgateway-auth"]["chain"]["middlewares"]
    assert [m["name"] for m in chain] == ["authgateway-forwardauth", "authgateway-strip-authorization"]


def test_the_removal_deletes_authorization(middlewares):
    assert middlewares["authgateway-strip-authorization"]["headers"]["customRequestHeaders"] == {"Authorization": ""}


def test_forwardauth_still_hands_the_identity_headers_on(middlewares):
    forward = middlewares["authgateway-forwardauth"]["forwardAuth"]
    assert {"X-Auth-User", "X-Auth-Scopes", "X-Auth-Tenant"} <= set(forward["authResponseHeaders"])
```

You can run it without a cluster. You need Git, Python 3 and Helm:

```bash
git clone https://github.com/Labs64/labs64.io-helm-charts.git
cd labs64.io-helm-charts
python3 -m venv .venv && .venv/bin/pip install pytest==9.2.0 pyyaml==6.0.4
.venv/bin/pytest scripts/test_authgateway_strip_authorization.py -q
```

All three tests pass. Without Helm on your path, they are skipped.

### Test what the module receives

Rendered YAML shows what you asked for, not what arrives. The [test repository](https://github.com/Labs64/labs64.io-tests/pull/26){:target="_blank"}{:rel="noopener nofollow"} runs a header-echo backend behind a copy of the first protected rule of AuditFlow's real `HTTPRoute`. The copy is made at run time, so the probe cannot drift from the charts. This is the central case from the [Robot Framework suite](https://github.com/Labs64/labs64.io-tests/blob/master/tests/common/e2e/gateway_headers.robot){:target="_blank"}{:rel="noopener nofollow"}:

```robotframework
The module receives the identity headers and no bearer token
    [Documentation]    The caller's Authorization header is used by ForwardAuth and then removed; the module
    ...                gets only the headers the Auth Gateway derived from it.
    [Tags]    auth    regression    e2e    local-k8s-only
    Create Session With Scope    ${SESSION}    ${AUDITFLOW_BASE_URL}    ${HEADER_ECHO_SCOPE}
    ${response}=    Call Header Echo    ${SESSION}
    ${received}=    Headers The Module Received    ${response}
    # Positive control first: the probe does see the gateway's headers, so an absent
    # Authorization is the gateway's doing and not an echo that cannot see headers.
    Dictionary Should Contain Key    ${received}    x-auth-user
    Dictionary Should Contain Key    ${received}    x-auth-tenant
    Dictionary Should Contain Key    ${received}    x-auth-scopes
    Dictionary Should Not Contain Key    ${received}    authorization
    ...    msg=The bearer token reached the module (RFC_03 Principle 1).
```

Copy the positive control. An echo service that sees no headers at all would also report "no `Authorization`", so the test first proves it can see the gateway's headers. The same suite checks that a request without a token gets 401, that spoofed `X-Auth-*` values are replaced, and that look-alike names such as `X_Auth_User` never reach the module. It runs only against a local `k3d-labs64io` cluster and skips on any other context.

## The outcome

| In the Labs64.IO chart | Before | After |
|---|---|---|
| Caller's `Authorization` reaches the module on protected routes | yes | no |
| Identity headers from the Auth Gateway | passed on | passed on |
| Request without a token | 401 at the edge | 401 at the edge |
| Middleware name in module routes | `authgateway-auth` | unchanged |
| Calls to the Auth Gateway per protected request | one | one; the removal runs inside Traefik |

## Trade-offs

- **Only `Authorization` is removed.** Cookies, API keys in custom headers and tokens in query strings still pass. Check what your clients send.
- **Public routes are unchanged.** A route marked `public: true` has no `forwardAuth`, so a token a client sends there reaches the module.
- **Some services need the token.** If a backend calls another API on the user's behalf with the same token, deleting the header breaks it. Decide how that service gets its credentials before you remove it.
- **The auth service still sees the token.** That is its job, so protect it and its logs accordingly.
- **Trusted headers need a closed back door.** A module that believes `X-Auth-User` must be reachable only through the gateway. A Kubernetes `NetworkPolicy` can enforce that; in the Labs64.IO charts it is optional and off by default.

## Apply it to your own services

1. Send one authenticated request to an echo backend behind your real middleware setup and look for `Authorization`.
2. If it is there, chain `forwardAuth` first and the removal second.
3. Give the chain the name your routes already reference, so you do not have to edit them.
4. Test three things: the header is gone, the identity headers arrive, and a request without a token gets 401.
5. Repeat the check after Traefik upgrades and route filter changes.

## Frequently asked questions

### Does Traefik forwardAuth remove the Authorization header?

Not by default. In our tests with Traefik v3.8.2, the backend received the header unchanged after a successful check. It is removed if you add a removal step, or if you list `Authorization` in `authResponseHeaders` and the auth service does not return it.

### How do I delete a request header in Traefik?

In a `headers` middleware, set the header to an empty string under `customRequestHeaders`.

### Can a Gateway API RequestHeaderModifier remove Authorization?

Yes, if `remove` is listed after the `forwardAuth` reference. Listed before it, the auth service receives no token. A route rule can hold only one `RequestHeaderModifier`.

### Does the order of Gateway API filters matter in Traefik?

Yes. On v3.8.2, filters ran in the order listed in the route rule, including `ExtensionRef` middlewares.

## Related reading

- [Verify once at the edge: the trusted identity header contract](/blog/2026/02/25/trusted-header-contract/)
- [Securing microservices with Keycloak and a Traefik auth proxy](/blog/2025/08/07/securing-microservices-with-keycloak-and-traefik-authproxy/)
- [Zero Trust in the Labs64.IO platform](/platform/zero-trust/)
