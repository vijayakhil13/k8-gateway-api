# Learn Gateway API using Envoy Gateway

Below is a GitHub‑ready step‑by‑step guide you can put into `README.md` for this repo.[1]

***

# Learn Gateway API using Envoy Gateway[1]

Notes for my YouTube tutorial on Gateway API.[1]

## 1. Create and use a kind cluster

```bash
kind create cluster --name gateway-api-demo
kubectl cluster-info
kubectl get nodes
```

## 2. Install Envoy Gateway via Helm

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.6.1 \
  -n envoy-gateway-system \
  --create-namespace
```

Verify CRDs are installed:

```bash
kubectl get crds | grep -Ei 'gateway|httproute|grpcroute|tcproute|udproute|tlsroute'
```

Check Envoy Gateway pod:

```bash
kubectl get pods -n envoy-gateway-system
```

## 3. Deploy the backend app (01-basic-deploy)

From the repo root:

```bash
cd 01-basic-deploy
```

Apply Deployment and Service:

```bash
kubectl apply -f deploy.yaml
kubectl apply -f svc.yaml
```

Confirm resources:

```bash
kubectl get deploy
kubectl get svc
kubectl get pods -l app=backend
```

Ensure labels line up:

- In `deploy.yaml` (pod template):

```yaml
metadata:
  labels:
    app: backend
    version: v1
```

- In `svc.yaml` (selector):

```yaml
spec:
  selector:
    app: backend
    version: v1
```

Both must match for the Service to route to the pods.

## 4. Verify Service endpoints

```bash
kubectl get endpoints backend
```

You should see something like:

```text
NAME      ENDPOINTS          AGE
backend   10.244.x.y:3000    1m
```

If it shows `<none>`, the Service has no ready pods; check:

```bash
kubectl get pods -l app=backend -o wide
kubectl describe pod <backend-pod-name>
kubectl logs <backend-pod-name>
```

## 5. Curl the backend from inside the kind node

Find the backend Service ClusterIP:

```bash
kubectl get svc backend
# Example:
# NAME      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
# backend   ClusterIP   10.96.115.64    <none>        3000/TCP   5m
```

Get the kind control‑plane container:

```bash
docker ps | grep kind
```

Exec into it:

```bash
docker exec -it <kind-control-plane-container-id> /bin/bash
```

From inside the container, curl the Service IP on port 3000:

```bash
curl <BACKEND_CLUSTER_IP>:3000
# e.g.
curl 10.96.115.64:3000
```

You should see the echo backend / app response.

Here is a GitHub‑ready section you can add to your `README.md` to document the URL rewrite behavior.

***

## 6. HTTPRoute with URL rewrite

In this step, Envoy Gateway fronts the `backend` Service and rewrites the request path from `/get` to `/replace` before sending it to the backend.[1][2]


Create `02-url-rewrite/rewrite-httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: http-filter-url-rewrite
  namespace: default
spec:
  parentRefs:
    - name: eg
  hostnames:
    - www.example.com          # Must match the Host header used in curl
  rules:
    - matches:
      - path:
          type: PathPrefix
          value: /get
      filters:
      - type: URLRewrite
        urlRewrite:
          path:
            type: ReplacePrefixMatch
            replacePrefixMatch: /replace
      backendRefs:
      - name: backend
        port: 3000
```

Apply the HTTPRoute:

```bash
cd 02-url-rewrite
kubectl apply -f rewrite-httproute.yaml
kubectl get httproute http-filter-url-rewrite
kubectl describe httproute http-filter-url-rewrite
```

Ensure the route is **Accepted** and attached to the `eg` Gateway.[3]

### 8.2 Verify URL rewrite via Envoy Gateway

You already have Envoy Gateway exposed via a Service in the `envoy-gateway-system` namespace:

```bash
kubectl get svc -n envoy-gateway-system
# Example:
# NAME                          TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)      AGE
# envoy-default-eg-xxxx         LoadBalancer   10.96.230.114   <pending>     80:30590/TCP  …
```

Port‑forward Envoy Gateway to your local machine:

```bash
kubectl port-forward svc/envoy-default-eg-xxxx 9099:80 -n envoy-gateway-system --address=0.0.0.0
```

In another terminal, send a request with the `Host` header matching the HTTPRoute hostname:

```bash
curl --verbose --header "Host: www.example.com" http://localhost:9099/get
```

The backend echo service will return a JSON payload. Before the rewrite, the `path` in the response is:

```json
"path": "/get"
```

After applying the rewrite route, the `path` field should show:

```json
"path": "/replace"
```

This confirms Envoy Gateway matched the `http-filter-url-rewrite` HTTPRoute and applied the `URLRewrite` filter.[2][1]

### 8.3 Notes

- The `hostnames` field in the HTTPRoute **must** match the `Host` header sent by the client (for example, `www.example.com`).[3]
- If you have another HTTPRoute for the same host and path (for example, the basic `/get` route from `01-basic-deploy`).
ß
