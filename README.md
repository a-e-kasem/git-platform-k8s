# Gitea on Kubernetes

Developers can create a private repository, clone it and push changes over HTTP at `git.local.test:8080`.

I deployed [Gitea](https://github.com/go-gitea/gitea) and PostgreSQL on a single-node kind cluster. My main question was whether I could keep the Git service reachable through Envoy while blocking direct access from an unrelated pod.

[Follow the request](#follow-the-request) · [Run locally](#run-locally) · [Check the result](#check-the-result) · [Lab limits](#lab-limits)

## What I verified

| Check | What I observed | What it tells me |
|---|---|---|
| Request Gitea through Envoy | `/api/healthz` returned `pass` for the database and cache. | The intended HTTP path worked after the policy changes. |
| Request Gitea directly from `net-test` | The same endpoint initially returned JSON. On the final check, the request timed out. | The test pod could no longer reach Gitea directly. |
| Contact PostgreSQL from `net-test` | `pg_isready` changed from `accepting connections` to `no response`. | The test pod lost direct database access while Gitea's database check still passed. |

> **The decision I changed**  
> I started with a rolling update. The old Gitea pod kept serving requests while its replacement repeatedly failed to lock the local queue database. I switched to `Recreate` so the old pod releases the lock first. Each update now involves a short outage.

## Follow the request

**Opening a repository through Envoy**

```mermaid
flowchart LR
    Client["Browser or Git CLI"] -->|"Local port 8080"| Forward["kubectl port-forward"]
    Forward -->|"HTTP listener on port 80"| Proxy["Envoy Proxy"]
    Proxy -->|"gitea-svc backend"| App["Gitea on port 3000"]
    App -->|"postgres-svc on port 5432"| DB[("PostgreSQL")]
    App --- Files[("Gitea data · 2 GiB")]
    DB --- Data[("Database · 1 GiB")]
```

The [Gateway](k8s/gateway/gateway.yaml) accepts the host `git.local.test`. The [HTTPRoute](k8s/gateway/httproute.yaml) tells Envoy which backend handles the request. Gitea keeps Git repositories and its local queue under `/data`. PostgreSQL holds application records such as users and repository metadata.

## Deployment decisions

| Choice | Reason | Trade-off |
|---|---|---|
| [Single Gitea replica](k8s/gitea/gitea-deployment.yaml) | The local queue needs exclusive access. Two pods on the same node could mount the same volume. | Horizontal scaling would require a different design. |
| [PostgreSQL StatefulSet](k8s/postgres/postgres.yaml) | The database pod reuses a dedicated claim across replacements. | One instance means database updates interrupt connections. |
| HTTP readiness and TCP liveness for Gitea | Readiness checks the database and cache. Liveness checks whether port 3000 accepts connections. | An open port alone cannot prove that requests succeed. |
| Ingress policies for [Gitea](k8s/gitea/gitea-networkpolicy.yaml) and [PostgreSQL](k8s/postgres/postgres-networkpolicy.yaml) | Restrict incoming pod traffic to the expected callers and ports. | Enforcement depends on the cluster network plugin. Egress remains unrestricted. |

## Run locally

Use Docker, Git, kind and kubectl on Linux. The lab used Kubernetes 1.34.0, Gitea 29.0.0, PostgreSQL 15 and Envoy Gateway 1.10.1. The steps below assemble the setup from the lab. I have not repeated the complete installation on a clean machine.

<details>
<summary>1. Prepare the cluster and credentials</summary>

```bash
git clone https://github.com/a-e-kasem/git-platform-k8s.git
cd git-platform-k8s
kind create cluster --name git-cluster --image kindest/node:v1.34.0
kubectl config current-context
kubectl get storageclass standard
```

Skip cluster creation if it already exists. Confirm the context is `kind-git-cluster` before applying anything. Run the remaining commands from the repository root.

```bash
kubectl apply -f k8s/namespace.yaml
git check-ignore -v k8s/postgres/postgres-secret.yaml
```

Confirm Git ignores the local Secret. Copy the template once and replace the password placeholder locally. Keep the database and role names consistent with the Gitea configuration.

```bash
(umask 077 && cp -n k8s/postgres/postgres-secret.example.yaml k8s/postgres/postgres-secret.yaml)
nano k8s/postgres/postgres-secret.yaml
kubectl apply -f k8s/postgres/postgres-secret.yaml
```

Apply files individually to avoid loading the example Secret over the real one.

</details>

<details>
<summary>2. Start PostgreSQL and complete Gitea setup</summary>

```bash
kubectl apply -f k8s/postgres/postgres-headless.yaml -f k8s/postgres/postgres-svc.yaml
kubectl apply -f k8s/postgres/postgres.yaml
kubectl rollout status -n git-platform statefulset/postgres --timeout=300s
```

Wait for PostgreSQL to become ready before continuing.

```bash
kubectl apply -f k8s/gitea/gitea-pvc.yaml -f k8s/gitea/gitea-configmap.yaml
kubectl apply -f k8s/gitea/gitea-svc.yaml -f k8s/gitea/gitea-deployment.yaml
kubectl get pods,pvc -n git-platform
```

Add this entry once to the browser machine's hosts file.

```text
127.0.0.1 git.local.test
```

Once the Gitea container is running, open a temporary connection for setup.

```bash
kubectl port-forward -n git-platform deployment/gitea-deployment 8080:3000
```

Visit [Gitea](http://git.local.test:8080/). Check the PostgreSQL host `postgres-svc:5432`, create an administrator account and complete installation. Gitea briefly closed its HTTP listener during my setup. Stop the temporary forward with Ctrl+C before reusing port 8080.

</details>

<details>
<summary>3. Configure Envoy and apply the ingress policies</summary>

The installer adds cluster-wide resources. Use it on the dedicated lab cluster.

```bash
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/v1.10.1/install.yaml
kubectl wait -n envoy-gateway-system --for=condition=Available deployment/envoy-gateway --timeout=300s
kubectl apply -f k8s/gateway/gatewayclass.yaml
kubectl apply -f k8s/gateway/gateway.yaml -f k8s/gateway/httproute.yaml
kubectl describe httproute gitea-route -n git-platform
```

Check that the route reports `Accepted=True` and `ResolvedRefs=True`. Confirm the proxy labels match the selectors in the Gitea policy.

```bash
kubectl get pods -n envoy-gateway-system --show-labels
kubectl apply -f k8s/postgres/postgres-networkpolicy.yaml -f k8s/gitea/gitea-networkpolicy.yaml
```

</details>

### Open Gitea

Keep this terminal open. The command selects the generated proxy Service for this Gateway.

```bash
ENVOY_SERVICE=$(kubectl get services -n envoy-gateway-system \
  -l 'gateway.envoyproxy.io/owning-gateway-namespace=git-platform,gateway.envoyproxy.io/owning-gateway-name=git-gateway' \
  -o jsonpath='{.items[0].metadata.name}')
kubectl port-forward -n envoy-gateway-system "service/${ENVOY_SERVICE}" 8080:80
```

## Check the result

In another terminal, check the same endpoint through the Gateway.

```bash
curl --fail --max-time 10 http://git.local.test:8080/api/healthz
```

Look for `pass` in both the database and cache checks. I tested Git operations earlier in development. I did not repeat a full Git push after the final security changes.

<details>
<summary>Reproduce the denied path from an unrelated pod</summary>

Use a fresh test name if a pod called `net-test` already exists. Run the checks separately. Both direct connections should time out while the Gateway health check continues to pass.

```bash
kubectl run net-test -n git-platform --image=postgres:15-alpine --restart=Never --command -- sleep 900
kubectl wait -n git-platform --for=condition=Ready pod/net-test --timeout=120s
kubectl exec -n git-platform net-test -- pg_isready -h postgres-svc -p 5432 -t 3
kubectl exec -n git-platform net-test -- wget -T 3 -qO- http://gitea-svc:3000/api/healthz
```

A DNS error or missing executable makes the result inconclusive. Remove only the temporary pod you created.

```bash
kubectl delete pod net-test -n git-platform
```

</details>

<details>
<summary>When the policies existed but direct requests still worked</summary>

**Observed** — Both Services initially answered requests from the test pod.

**Check** — I compared the pod labels with the policy selectors and repeated the HTTP request using the Gitea pod IP. That request also succeeded. The kindnet logs showed timeouts while watching Kubernetes resources.

**Finding** — The policies existed before I could demonstrate enforcement. The logs suggested a synchronization problem. I could not establish the exact cause of the timeouts.

**Fix and verification** — After restarting kindnet and allowing it to synchronize, I repeated both direct requests. They timed out. The Gateway health check still passed.

</details>

## Documentation

- [Architecture](docs/architecture.md)
- [Troubleshooting](docs/troubleshooting.md)

## Lab limits

The cluster uses local HTTP, a single node and local volumes. Losing the node or deleting the cluster can destroy the data. I did not test backup restoration or size resources under sustained load.

To stop local access, close the port-forward and remove the hosts entry if you added it for this lab. This leaves the cluster and its data intact.

---

[Gitea](https://github.com/go-gitea/gitea) · DevOps by [Kasem](https://github.com/a-e-kasem)
