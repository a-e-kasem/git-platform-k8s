# Troubleshooting

[Back to README](../README.md) · [Architecture](architecture.md)

These are the failures I encountered while deploying Gitea on kind. Each case records the symptom, the evidence that narrowed it down, and the change or check that followed. The outcomes refer to the local lab, not to a new test run.

## Start with the evidence

Run the commands from the repository root on the lab machine. Confirm the context is kind-git-cluster before making changes.

```bash
kubectl config current-context
kubectl get pods,svc,pvc -n git-platform
kubectl get gatewayclass
kubectl get gateway,httproute,networkpolicy -n git-platform
```

Inspect the workload, its events and its previous container logs before changing configuration.

## 1. PostgreSQL connection test did not receive a password

**Observed** — The temporary psql client reported:

```text
fe_sendauth: no password supplied
```

**Check** — I distinguished an authentication failure from a DNS or unreachable-port problem. PostgreSQL had responded to the client, but the interactive test did not supply a password.

**Finding** — The test command failed to pass credentials to psql. This did not establish that the database password was wrong.

**Fix and verification** — I ran the client inside postgres-0, using the existing environment variable rather than placing a literal password in the command. Before applying the network policies, the following check returned one row containing 1.

```bash
kubectl exec -n git-platform postgres-0 -- sh -c '
  PGPASSWORD="$POSTGRES_PASSWORD" psql -h postgres-svc -U gitea -d gitea -c "SELECT 1;"
'
```

After applying the restrictive policies, this exact Service-based test from the database pod may be blocked. Use a local database check or the Gitea health endpoint for the final deployment. pg_isready on its own does not verify password authentication.

## 2. The initial installation interrupted HTTP access

**Observed** — The browser connection dropped and port-forward reported a connection refusal on port 3000.

**Check** — I inspected the pod status and Gitea logs.

```bash
kubectl get pods -n git-platform -l app=gitea
kubectl logs -n git-platform deployment/gitea-deployment --tail=50
```

The pod was Running with zero container restarts. The logs showed this sequence:

```text
Installation completed!
HTTP Listener: 0.0.0.0:3000 Closed
ORM engine initialization successful!
Listen: http://0.0.0.0:3000
```

**Finding** — Gitea temporarily closed and reopened its listener after completing installation. This was not evidence of a container crash.

**Fix and verification** — I reopened the port-forward after the listener returned and reached the signed-in Gitea dashboard.

For initial setup, the direct connection is:

```bash
kubectl port-forward -n git-platform deployment/gitea-deployment 8080:3000
```

For normal access after configuring Envoy, use the Gateway port-forward from the README instead.

## 3. A rolling update could not start the replacement Gitea pod

**Observed** — The rollout timed out with one old replica pending termination. The old pod was ready; the new pod was not ready and repeatedly restarted.

**Check** — I inspected the strategy, ReplicaSets, events and previous container logs.

```bash
kubectl get deployment gitea-deployment -n git-platform -o jsonpath='{.spec.strategy.type}{"\n"}'
kubectl get rs,pods -n git-platform -l app=gitea
```

Use the name of the failing pod in the following commands (replace the placeholder):

```bash
POD=replace-with-failing-pod-name
kubectl describe pod "$POD" -n git-platform
kubectl logs "$POD" -n git-platform --previous --tail=30
```

The strategy was RollingUpdate. The previous logs contained:

```text
unable to lock level db at /data/gitea/queues/common: resource temporarily unavailable
Unable to create notification-service queue
```

**Finding** — The old and new Gitea pods overlapped on the same node and shared the local data volume. The queue lock prevented the replacement from completing startup. The startup probe failure was a consequence of the application not listening, not the demonstrated root cause.

**Fix and verification** — I changed the [Deployment](../k8s/gitea/gitea-deployment.yaml) to Recreate so the previous instance would stop before the replacement started. When changing the strategy, remove any stale rollingUpdate parameters.

```yaml
spec:
  strategy:
    type: Recreate
    rollingUpdate: null
```

```bash
kubectl apply --dry-run=server -f k8s/gitea/gitea-deployment.yaml
kubectl apply -f k8s/gitea/gitea-deployment.yaml
kubectl rollout status deployment/gitea-deployment -n git-platform --timeout=360s
```

The Gitea health endpoint subsequently returned pass for cache and database. Later rollouts also completed with one ready pod.

Recreate deliberately introduces downtime during updates. Increasing probe delays alone would not resolve a lock held by another running instance.

## 4. The Metrics API was unavailable

**Observed** — kubectl top failed with Metrics API not available.

**Check** — Initially, neither the metrics-server Deployment nor its APIService existed. After installing Metrics Server, its APIService reported False (MissingEndpoints).

```bash
kubectl get deployment metrics-server -n kube-system
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl logs -n kube-system deployment/metrics-server --tail=40
```

The logs showed:

```text
tls: failed to verify certificate: x509: cannot validate certificate
for 172.18.0.2 because it doesn't contain any IP SANs
```

**Finding** — Metrics Server could not verify the kubelet certificate for the node IP address. Installing the metrics components did not make the Metrics API usable.

**Fix and verification** — For this local lab, I used the container runtime's statistics rather than disabling certificate verification.

```bash
docker exec git-cluster-control-plane crictl stats
```

I observed approximately 105 MB of memory for Gitea and 25 MB for PostgreSQL in one sample. I used these as rough inputs for initial resource allocation, not as peak-load measurements.

This workaround does not repair the Metrics API or enable CPU-based HPA. A functioning metrics pipeline with proper kubelet certificate verification is still necessary for that approach.

## 5. NetworkPolicies existed but traffic was still allowed

**Observed** — After applying both ingress policies, an unrelated net-test pod could initially reach PostgreSQL and Gitea. Direct access to the Gitea pod IP also worked.

**Check** — I compared the live policies with the application and Envoy labels, then inspected kindnet logs.

```bash
kubectl get networkpolicy -n git-platform
kubectl get pods -n git-platform --show-labels
kubectl get pods -n envoy-gateway-system --show-labels
kubectl logs -n kube-system daemonset/kindnet --tail=100
kubectl get --raw='/readyz'
```

The logs included repeated failures watching NetworkPolicies and other Kubernetes resources: DNS resolution timeouts, TCP connection timeouts and TLS handshake timeouts. The API readiness check returned ok. A direct IPv4 request to the API server from the kind node also succeeded.

**Finding** — The policy objects existed, but their enforcement had not been demonstrated. The logs pointed to an unhealthy or unsynchronized kindnet controller. The underlying reason for the earlier API connectivity timeouts was not established.

**Fix and verification** — I restarted kindnet in the dedicated lab cluster and observed its policy controller connect to the API server, synchronize its informer caches and sync nftables rules. The node also showed the nfnetlink_queue and nft_queue kernel modules loaded.

The following restart is a recovery action for this observed condition, not a normal installation step. It can temporarily disrupt networking. Do not run it blindly on a shared or production cluster.

```bash
kubectl rollout restart daemonset/kindnet -n kube-system
kubectl rollout status daemonset/kindnet -n kube-system --timeout=180s
kubectl logs -n kube-system daemonset/kindnet --tail=50
```

With the original test pod still present, I repeated the same checks:

```bash
kubectl exec -n git-platform net-test -- pg_isready -h postgres-svc -p 5432 -t 3
kubectl exec -n git-platform net-test -- wget -T 3 -qO- http://gitea-svc:3000/api/healthz
```

| Check | Before synchronization | After synchronization |
|---|---|---|
| PostgreSQL from net-test | accepting connections | no response |
| Gitea from net-test | API returned pass | download timed out |
| Gitea through Envoy | API returned pass when forwarded | API returned pass when forwarded |

The two negative checks together with the successful Gateway health check supported the intended ingress behavior. They do not prove isolation of all possible traffic or continued enforcement after future node failures.

The README contains the temporary test pod creation and cleanup commands if the original pod is no longer present.

## 6. The local URL stopped responding after closing the forward

**Observed** — curl reported that it could not connect to git.local.test port 8080.

**Check** — I checked the active port-forward session. In this lab, the generated Envoy LoadBalancer Service had no external IP, and the local hosts entry pointed at loopback.

**Finding** — The hostname alone did not expose the cluster. Without a running forward, nothing was accepting the intended connection on the local port.

**Fix and verification** — I opened the Envoy Service port-forward again and ran the health request from another terminal.

```bash
curl --fail --max-time 10 http://git.local.test:8080/api/healthz
```

The database and cache checks both returned pass. Gateway route acceptance alone cannot verify end-to-end client access.

## Lessons learned

- A healthy pod does not guarantee the application's dependency connections are working.
- ReadWriteOnce does not guarantee single-pod access.
- A created NetworkPolicy does not prove that the network plugin enforces it.
- Check both the allowed and denied paths when validating network isolation.
- Separate a local access failure from an application or database failure.

I did not repeat the full Git workflow after the final hardening changes, and I did not test recovery from data loss.

---

DevOps by [Kasem](https://github.com/a-e-kasem)
