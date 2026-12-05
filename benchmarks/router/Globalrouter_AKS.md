# Dynamo Global Router: two-cluster AKS setup and findings

December 5, 2026

## Summary

Load-aware routing across two AKS clusters works with the multi-region design: Relay push mode, the Global Discovery Service (GDS), and session affinity. Under load, new sessions spilled from the local cluster to the remote one. Every session's later turns stayed on its pool, and losing a pool's Relay moved its sessions without a failed request.

- **What was built:** Dyn-Bench (South Africa North) and DynamoTestCluster (Spain Central) each run disaggregated Dynamo deployments (DGDs) serving Qwen3-0.6B, one DGD per pool. Each pool has an operator-managed PoolRelay that pushes the pool's readiness and load to the Global Router inside the Global Frontend. Pools and router replicas find each other through GDS.
- **Outcome:** a burst of 40 concurrent sessions split 22 local and 18 remote, all succeeding, and all 40 second turns returned to their pool. With one pool's Relay stopped, its sessions moved to the other pool. Pools were added, shrunk and removed while running: GDS and the Global Frontend followed each change within seconds, and a removed pool's sessions moved on their next turn.
- **Status:** running as of the date above, with three pools: two on Dyn-Bench and one on DynamoTestCluster. It uses one ND96 H100 node on Dyn-Bench (about $100 an hour; 6 of its 8 GPUs in use) and 4 H100 GPUs on DynamoTestCluster.

## Architecture

The Global Router chooses a pool for each session from state the pools push to it. Each pool's own Frontend and KV router then choose the workers. The Global Router is not a separate process: it's the pool selector inside the Global Frontend binary (crate `dynamo-global-router`). Solid lines carry the request or pool state; the dashed line is registration with GDS.

![One request through the two-cluster setup: 7 steps](global-router-two-cluster-architecture.png)

1. **Registration, before any request.** Each PoolRelay registers its pool with GDS (`POST /pools`): its region and Frontend URL. It renews every 5 seconds on a 15-second lease. The Global Frontend registers its state listener as a router replica (`POST /routers`) and reads the pool list (`GET /pools`).
2. **State push.** Each PoolRelay reads the router list from GDS and connects to the Global Frontend's state listener. It streams the pool's catalog and readiness, plus two kinds of load: in-flight requests from the pool Frontend, and KV occupancy and capacity from the workers' KV events.
3. **Request.** The client sends an OpenAI-compatible request to the Global Frontend.
4. **Pool choice.** The Global Router keeps a session on its pinned pool. A new session goes to the least full pool in the nearest region. A session moves only when another pool has more than twice its pool's spare room, or when its pool is full or not ready.
5. **Forward.** The raw HTTP request goes, untokenized, to the chosen pool's Frontend: in-cluster for Dyn-Bench, or through DynamoTestCluster's IP-locked LoadBalancer.
6. **Inside the pool.** The pool Frontend's KV router picks a prefill worker, then a decode worker, and NIXL moves the KV cache between them.
7. **Response.** Tokens stream back through the Global Frontend to the client.

A pool counts as eligible only while its PoolRelay's view is live and ready. Losing the Relay withdraws the pool, so its sessions move.

## What was deployed

Each cluster runs a pool in namespace `gr-test`: a DGD named `qwen-pool`. The scaling tests added a second pool, `qwen-b`, on each cluster; it remains on Dyn-Bench only (see [Scaling pools on the fly](#scaling-pools-on-the-fly)). The Global Frontend and GDS run only in Dyn-Bench.

| | Dyn-Bench | DynamoTestCluster |
| --- | --- | --- |
| Region | South Africa North | Spain Central |
| Platform | Dynamo 1.7.0 operator (nightly) | Dynamo 1.7.0 operator (nightly) |
| Pool DGD `qwen-pool` | Frontend with KV router; 2 prefill + 2 decode TP1 vLLM workers | Same |
| GPUs | 4 H100 on one ND96isr H100 v5 node | 4 H100 across NC40ads and NC80adis H100 v5 nodes |
| KV transfer (NIXL) | UCX over InfiniBand (`rc,cuda_copy`, shared HCA device) | LIBFABRIC over TCP, KV staged in host memory |
| Model source | Hugging Face | Copied from Dyn-Bench through an in-cluster relay |
| PoolRelay | Pushes to the Global Frontend in-cluster | Pushes to the Global Frontend through its IP-locked LoadBalancer |
| Also runs | Global Frontend (with the Global Router), GDS | — |

**Settings that matter for routing:**

- **Workers:** `--max-num-seqs 8`, so each pool reports a small capacity and a modest burst fills it. KV events are enabled (`--kv-events-config`) so the PoolRelay can report capacity and KV occupancy.
- **Pool Frontend:** `DYN_SERVING_LOAD_PUBLISH=1`, so it publishes in-flight request counts to its PoolRelay.
- **PoolRelay:** the operator's `DynamoPoolRelay` resource, one per pool, named after its DGD. The operator scopes it to that DGD's current Dynamo namespaces, including the hash-suffixed worker namespaces that change on each rollout, and sets `DYN_NAMESPACE` to the DGD's namespace. Push mode is set through environment variables: `DYN_RELAY_GLOBAL_DISCOVERY_URL`, `DYN_RELAY_ROUTING_POOL` (`<cluster>/gr-test/<DGD>`), `DYN_RELAY_ROUTING_POOL_REGION` and `DYN_RELAY_ROUTING_POOL_FRONTENDS`. It registers its pool with GDS and pushes state to every router replica GDS lists.
- **Global Frontend:** `--router-policy=affinity --region=dynbench`. It reads pools from GDS (`--global-discovery-url`), receives Relay state on `--relay-view-port 50051`, and registers itself as a router replica (`--router-replica-id`, `--router-advertise-url`).
- **GDS:** `--pool-discovery=registrations --router-discovery=registrations`, with in-memory storage and one replica. Leases last 15 seconds, renewed every 5.

**Images:** `vllm-runtime-nightly` for workers, and `dynamo-planner-nightly` for pool Frontends and PoolRelays. The Global Frontend and GDS have no published images, so they were built from `main` (as of 2026-12-02) and pushed to a private registry.

**Network exposure.** The two regions have no private link: both VNets use `10.224.0.0/12`, so they can't be peered. Cross-cluster traffic therefore goes through public LoadBalancers that accept only listed source addresses.

| Endpoint | Cluster | Port | Used by | Accepts |
| --- | --- | --- | --- | --- |
| Global Frontend state listener | Dyn-Bench | 50051 | Both PoolRelays (state push) | Both clusters' outbound IPs; Dyn-Bench's VNet range |
| GDS | Dyn-Bench | 8080 | DynamoTestCluster's PoolRelay | DynamoTestCluster's outbound IP |
| Pool Frontend | DynamoTestCluster | 8000 | Global Frontend (forwarded requests) | Dyn-Bench's outbound IP |
| Model relay | DynamoTestCluster | 8080 | Dyn-Bench (one-time model upload) | Dyn-Bench's outbound IP |

## Test results

All three behaviours the design promises showed up, with no failed requests. Every request went through the Global Frontend with a session ID header (`x-dynamo-session-id`).

| Test | Dyn-Bench (local) | DynamoTestCluster | Result |
| --- | --- | --- | --- |
| Burst: 40 new sessions, 0.05 s apart, 6,000 output tokens each | 22 | 18 | 40 of 40 returned 200; sessions spilled to the remote pool once the local one filled |
| Second turn for each of the 40 sessions, one at a time | 22 | 18 | 40 of 40 affinity hits; every session returned to its first pool |
| Dyn-Bench's PoolRelay stopped; 3 of its sessions sent again | 0 | 3 | 3 of 3 returned 200; all 3 moved (3 "move" pin writes) |
| PoolRelay restarted | — | — | Re-attached through GDS with no errors |

**Where the spill began.** Each pool reports a capacity of 32. That's two KV pools (prefill and decode) of 16 slots each, counted together, although a request needs one of each. Affinity moves new sessions to another pool when that pool has more than twice the local pool's spare room. That predicts the spill starting near 17 requests in flight locally; it started at 22. Report delay during a 2-second burst is the likely cause. The Global Frontend exports no occupancy metric, so this can't be confirmed yet.

**Registration confirmed in GDS:** two pools, `dynbench/gr-test/qwen-pool` and `dyntest/gr-test/qwen-pool`, each with its region and Frontend URL, plus one router replica, the Global Frontend, at its state listener's address.

**Not yet tested:** a GDS restart (in-memory registrations drop for one lease), more than one Global Frontend replica or one per region, the DynamoDB-backed affinity and registration stores, and steady mixed traffic rather than a single burst.

## Scaling pools on the fly

Pools were added, shrunk and removed with the system serving traffic, and every request returned 200. GDS, the Global Frontend and routing followed each change within seconds, with no restarts of GDS, the Global Frontend or the existing pools. The new pool, `qwen-b`, was a second DGD of 2 prefill + 2 decode workers with its own `DynamoPoolRelay`.

**GDS pool list over time** (UTC, sampled every 2 seconds):

| Time | Action | GDS pools | Notes |
| --- | --- | --- | --- |
| 23:33:50 | Added `qwen-b` on Dyn-Bench | 2 → 3 at 23:35:44 | Registered 1 minute before the DGD reported Ready; the readiness gate keeps traffic off it until then. The Global Frontend added it 1 second later. |
| 23:37:32 | Added `qwen-b` on DynamoTestCluster | 3 → 4 at 23:39:11 | Registered across regions through GDS's IP-locked LoadBalancer |
| 23:40:44 | Dyn-Bench `qwen-b` workers 2 + 2 → 1 + 1 | 4, unchanged | The PoolRelay's reported capacity fell from 2 workers × 8 = 16 to 8 per role |
| 23:42:30 | Deleted DynamoTestCluster's `qwen-b` DGD, its PoolRelay left running | 4 → 3 at 23:42:50 | With no model left to serve, the Relay stopped renewing, and the registration expired after its 15-second lease. The Global Frontend removed the pool at 23:42:55. |
| 23:44:16 | Deleted that PoolRelay and its LoadBalancer | 3, unchanged | No visible effect |

**Where new sessions went:**

| Test | Dyn-Bench `qwen-pool` | Dyn-Bench `qwen-b` | DynamoTestCluster `qwen-pool` | DynamoTestCluster `qwen-b` |
| --- | --- | --- | --- | --- |
| 64 new sessions, all four pools at full size | 25 | 22 | 8 | 9 |
| 40 new sessions, Dyn-Bench `qwen-b` halved | 18 | 14 | 4 | 4 |
| Second turn for the 64, after DynamoTestCluster `qwen-b` was removed | 25 | 31 (22 + 9 moved) | 8 | 0 |

- **New pools take traffic as soon as they're ready.** With two pools in the local region, new sessions spread across both before spilling to the remote cluster: 47 stayed local and 17 spilled.
- **A smaller pool takes fewer new sessions.** After halving, Dyn-Bench's `qwen-b` took 14 against `qwen-pool`'s 18. Per unit of capacity it was the fuller pool, though the split was modest, likely because of report delay during the burst.
- **Removing a pool moves exactly its own sessions.** The 9 sessions pinned to DynamoTestCluster's `qwen-b` each moved on their next turn (9 "move" pin writes), to the least full pool in the local region. Every other session stayed on its pool.

**Limits of this test:** the removed pool's sessions were idle when it went. A request still running on a pool when it disappears was not tested and would most likely fail. A removed pool stays listed in GDS for up to one lease (15 seconds); the Global Frontend's readiness gate keeps traffic off it meanwhile.

**One requirement:** with more than one pool in a Kubernetes namespace, each pool needs its own Relay scoped to its DGD. A hand-deployed Relay with `--watch-all` would merge the pools' load into one. Its namespace list can't be written by hand either, because worker namespaces carry a spec hash that changes on every rollout. The operator's `DynamoPoolRelay` handles both.

## Issues found and workarounds

Seven issues remain open, six have workarounds in place, and three were resolved during the test.

| Issue | Area | Status | Workaround or effect |
| --- | --- | --- | --- |
| Capacity counted twice (prefill + decode) | Dynamo | Open | None; pools look half as full, so spill to the other cluster comes late |
| No published Global Frontend or GDS images | Dynamo | Open | Built from source into a private registry; both can run only on Dyn-Bench |
| No occupancy metric in the Global Frontend | Dynamo | Open | Query a PoolRelay with `grpcurl` |
| Relay attach errors omit the cause | Dynamo | Open | Test the connection by hand |
| One GDS replica (in-memory) and one Global Frontend replica | Setup | Open | A restart drops registrations for about 5–15 s |
| Cross-region traffic is plaintext | Setup | Open | Source-IP allowlists only |
| Dyn-Bench `nodepool1` shows provisioning state Failed | Cluster | Open | Nodes Ready; reconcile with `az aks update` |
| NIXL's UCX backend hangs on NC-series H100 (no InfiniBand) | Cluster | Worked around | LIBFABRIC over TCP, KV staged in host memory; slower |
| NIXL stalls on Dyn-Bench without the RDMA device | Cluster | Worked around | `rdma/hca_shared_devices_a: 1` and `UCX_TLS=rc,cuda_copy` |
| Hugging Face downloads crawl on DynamoTestCluster | Cluster | Worked around | Model copied through an in-cluster relay; lost if that pod restarts |
| LoadBalancer allowlist blocks in-cluster callers | Cluster | Worked around | Allow the VNet range `10.224.0.0/12` |
| No VNet peering (both VNets `10.224.0.0/12`) | Cluster | Worked around | Public LoadBalancers that accept only listed IPs |
| vLLM disaggregated serving needs `--kv-transfer-config`; `nvext.ignore_eos` rejected; `:latest` images need `runtimeVersionOverride` | Dynamo | Worked around | Set each explicitly; use top-level `ignore_eos` |
| Manual PoolRelay with `DYN_NAMESPACE=relay` drops Frontend load | Dynamo (docs) | Resolved | Operator `DynamoPoolRelay` sets the right namespace |
| A `--watch-all` Relay merges pools in one namespace | Dynamo | Resolved | One `DynamoPoolRelay` per DGD |
| Dyn-Bench LoadBalancers stuck pending (orphaned `gpuh100pool` NICs) | Cluster | Resolved | Deleted the stopped pool and its two NICs |

## Recommendations

The design works as drawn. The changes below would make it easier to deploy and to trust under load.

1. **Fix the PoolRelay manual manifest.** Set `DYN_NAMESPACE` to the DGD's Dynamo namespace, and say why: the Frontend's load is credited only when it lands in the Relay's namespace. Better still, have the Relay warn when it sees Frontend load it can't attribute.
2. **Count disaggregated capacity per role.** Take the smaller of the prefill and decode capacities instead of their sum. The roles are already in the Relay's readiness data.
3. **Export what affinity routes on.** For example `dynamo_global_frontend_pool_occupancy{pool,kind="slots|kv"}` and a "load known" gauge per pool, so spill decisions can be checked on a dashboard.
4. **Publish Global Frontend and GDS images** next to the other nightly images, and add a Kubernetes example with push mode and GDS.
5. **Include the cause in the Relay's attach errors** (connection refused, timeout, TLS, protocol).
6. **NIXL on clusters without RDMA:** reproduce the UCX `create_backend` hang on NC-series H100 VMs, and document the LIBFABRIC-over-TCP fallback.
7. **Next tests on this setup:** a GDS restart, two Global Frontend replicas (one per region, as in the design), DynamoDB-backed stores, and steady mixed traffic.
