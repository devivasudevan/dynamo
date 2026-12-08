# Dynamo Global Router: two-cluster AKS setup and findings

December 8, 2026

## Summary

Load-aware routing across two AKS clusters works with the multi-region design: Relay push mode, the Global Discovery Service (GDS), and session affinity. Under load, new sessions spilled from the local cluster to the remote one. Every session's later turns stayed on its pool, and losing a pool's Relay moved its sessions without a failed request.

- **What was built:** Dyn-Bench (South Africa North) and DynamoTestCluster (Spain Central) each run disaggregated Dynamo deployments (DGDs) serving Qwen3-0.6B, one DGD per pool. Each pool has an operator-managed PoolRelay that pushes the pool's readiness and load to the Global Router inside the Global Frontend. Pools and router replicas find each other through GDS.
- **Outcome:** a burst of 40 concurrent sessions split 22 local and 18 remote, all succeeding, and all 40 second turns returned to their pool. With one pool's Relay stopped, its sessions moved to the other pool. Pools were added, shrunk and removed while running: GDS and the Global Frontend followed each change within seconds, and a removed pool's sessions moved on their next turn.
- **Multi-turn sessions:** session affinity served 89–94% of follow-up prompt tokens from cache, against 66–68% under round-robin, and computed half the prefill tokens. Under heavy load it kept 86–87% of traffic in the local region, so its median time to first token was 109–149 ms against round-robin's 67 ms. Round-robin's 90th percentile was 10–12 s, against 1.3–1.5 s for affinity.
- **Status:** running as of the date above, with three pools: two on Dyn-Bench and one on DynamoTestCluster. Two Global Frontend replicas run a build of PR #20247, sharing session affinity through DynamoDB Local. It uses one ND96 H100 node on Dyn-Bench (about $100 an hour; 6 of its 8 GPUs in use) and 4 H100 GPUs on DynamoTestCluster.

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

Each cluster runs a pool in namespace `gr-test`: a DGD named `qwen-pool`. The scaling tests added a second pool, `qwen-b`, on each cluster; it remains on Dyn-Bench only (see Scaling pools on the fly). The Global Frontend and GDS run only in Dyn-Bench.

|  | Dyn-Bench | DynamoTestCluster |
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

## Multi-turn sessions: affinity against round-robin

Session affinity halved prefill work and served 89–94% of follow-up prompt tokens from cache, against 66–68% under round-robin. Under heavy load, though, affinity's median TTFT was worse, because it kept 86–87% of traffic in the local region.

**Workload.** A client pod in Dyn-Bench sent conversations through the Global Frontend, one `x-dynamo-session-id` per conversation. Each conversation had a shared 1,000-token system prompt, a unique 3,000-token document in turn 1, then 4–8 follow-up turns of about 100 tokens, each resending the full history. Every turn generated 150 tokens.

- **Light load:** 120 conversations, 16 at a time (731 requests).
- **Heavy load:** 360 conversations, 96 at a time (2,200 requests), more than the pools can serve at once.

Each run restarted the Global Frontend with an empty affinity table and used fresh text, so no run reused another's cache. Every condition ran twice, and all 11,724 requests succeeded.

**Pools.** `dynbench/gr-test/qwen-pool` (2 prefill + 2 decode), `dynbench/gr-test/qwen-b` (1 + 1) and `dyntest/gr-test/qwen-pool` (2 + 2). The Global Frontend runs in Dyn-Bench, so affinity treats Dyn-Bench as the nearest region.

| Load | Policy | Follow-up cache hit | Prefill tokens computed | Pool changes per 100 turns | Turns sent to DynamoTestCluster | TTFT p50 | TTFT p90 | Time to finish |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Light | Affinity | 94% | 0.54M | 0 | 0% | 43 ms | 60 ms | 54 s |
| Light | Round-robin | 68% | 1.32–1.33M | 67–68 | 33% | 66–67 ms | 1.05–1.10 s | 69–70 s |
| Heavy | Affinity | 89% | 2.08–2.13M | 5–7 | 13–14% | 109–149 ms | 1.3–1.5 s | 48–52 s |
| Heavy | Round-robin | 66% | 4.11–4.20M | 68 | 33% | 67–68 ms | 10.2–12.2 s | 117–120 s |

Ranges span the two runs. Follow-up cache hit is the share of prompt tokens on turns 2 and later served from the prefix cache (`usage.prompt_tokens_details.cached_tokens`). TTFT is measured at the client, on turns 2 and later.

- **Prefill work halves.** Round-robin still reaches 66–68% because every pool caches the shared system prompt and keeps stale copies of earlier turns. Affinity reaches 89–94% and computes 2–2.5× fewer prefill tokens.
- **Each cache hit saves little time with this model.** On the same Dyn-Bench pool, a warm turn took 46–48 ms and a cold one 68–70 ms. Qwen3-0.6B prefills 4–5k tokens in milliseconds; larger models save far more per hit.
- **Round-robin's tail comes from the remote pool, not from cache misses.** A third of its turns go to DynamoTestCluster, where the first token takes about 1 s: about 300 ms for the cross-region hop and about 700 ms in the pool, from the TCP KV-transfer workaround. Under heavy load the queue there reaches 10–12 s, and round-robin took more than twice as long to finish.
- **Under heavy load, affinity packs the local region.** It kept 86–87% of requests on the two Dyn-Bench pools, where warm turns took 83–118 ms against 47 ms under round-robin. The remote pool limits how much can spill: it is slow and saturates, and at this load demand exceeds what all three pools can serve. A Global Frontend built with the capacity fix for #20201 behaved the same in a paired run: 14% of requests went remote and median TTFT was 115 ms, against 122 ms without the fix. It moved sessions twice as often, though (15 against 7 per 100 turns). Without the fix, affinity made 99–123 pool moves per run to relieve load, and each moved session lost its cache on its next turn.

The remote pool is slow for a reason specific to this setup: DynamoTestCluster has no RDMA. With a remote pool as fast as the local ones, round-robin's tail would shrink, but the cache and prefill results would not change.

**Capacity fix at medium load.** With the fix for #20201, affinity spills to the remote pool at the local pools' real occupancy: 13–14% of requests went to DynamoTestCluster, against 5–9% without it. The runs used 48 concurrent conversations and alternated images (old, fixed, old, fixed). A request to DynamoTestCluster every 2 s kept its load reported throughout.

| Global Frontend | Requests to DynamoTestCluster | Session moves per run | Follow-up cache hit | TTFT p50 | TTFT p90 |
| --- | --- | --- | --- | --- | --- |
| Without the fix | 5–9% | 25–44 | 91–93% | 49–51 ms | 84–563 ms |
| With the fix | 13–14% | 96–154 | 85–88% | 50–53 ms | 844–1,090 ms |

The Dyn-Bench pools held a median of 10–13 requests in flight against a real capacity of 24. Without the fix they read about 25% full, and with it about 50%, so the idle remote pool met the 2× spare-capacity rule sooner. The 90th percentile rose because the remote pool takes about 1 s to the first token here; with a remote pool as fast as the local ones, earlier spill would cost little, and `--headroom-factor` sets how eager it is. At 96 conversations, where all three pools are full, the fix did not change the remote share (14% either way).

## Outage and recovery

Cutting DynamoTestCluster off for 152 s under live traffic lost no conversations: 92 attempts failed, all in the first 61 s, and each succeeded on a client retry against a Dyn-Bench pool. After the network came back, the pool served users again within 6 s.

**Test.** 2,000 multi-turn conversations, 48 at a time, about 12,200 requests over 6 minutes; the client retried a failed turn up to 5 times, 2 s apart. At 63 s, each cluster's egress IP was removed from the other's LoadBalancer allowlists (GDS and the Global Frontend's state endpoint in Dyn-Bench, the pool Frontend in DynamoTestCluster). DynamoTestCluster's pool Frontend and Relay pods were then restarted, because Azure keeps already-open connections alive after an allow rule goes. The allowlists were restored 152 s later. The Global Frontend ran the build with the capacity fix.

| Seconds from the cut | Event |
| --- | --- |
| +2 | Last request served by DynamoTestCluster |
| +2 to +10 | 20 attempts fail |
| +6 | A direct probe to DynamoTestCluster's Frontend starts failing |
| +40 to +61 | 72 more attempts fail |
| +61 | Last failure; the old Relay pod was force-killed at about +60 |
| +76 | GDS drops the pool |
| Restore +2 | GDS lists the pool again; the probe succeeds |
| Restore +6 | First user request served by DynamoTestCluster again |

|  | Before the cut | During the outage | After restore |
| --- | --- | --- | --- |
| Attempts | 2,139 | 5,339 | 4,715 |
| Failed attempts | 0 | 92 (503 from the Global Frontend) | 0 |
| Served by DynamoTestCluster | 316 (15%) | 6, in the first 2 s | 683 (14%) |
| TTFT p50 / p90 | 56 / 912 ms | 56 / 81 ms | 59 / 914 ms |

39 turns in 39 conversations were affected. Each failed 1–3 times and then succeeded on a Dyn-Bench pool, taking about 21.5 s instead of under 1 s. The p90 fell during the outage only because the slow remote pool was out of use.

- **The PoolRelay ignores SIGTERM.** A deleted Relay pod keeps running until Kubernetes kills it at the 60 s grace deadline; it took 62 s with the network healthy as well. Meanwhile it keeps renewing its GDS lease and its Global Frontend connection, so a pool stays listed for up to 75 s after any Relay restart. That is why GDS took 76 s here rather than about 15 s. Filed as [#20250](https://github.com/ai-dynamo/dynamo/issues/20250).
- **The Global Frontend kept routing to the cut-off pool until its Relay died.** Failures stopped at +61 s, when the old Relay was killed, and 15 s before GDS dropped the pool. A real outage that takes the Relay down at once should shorten this window; that is an inference, since this test kept the old Relay alive.
- **Each failed request costs 5 s.** The Global Frontend waits 5 s on an unreachable pool, returns 503 and does not try another pool, so recovery depends on clients retrying.
- **Recovery needs no action.** The pool was back in GDS within 2 s, served users within 6 s, and returned to its usual 14% share.

This is one run, and the restarted pods took about 57 s to start because they pull a `:latest` image each time.

### Workers killed instead of the network cut

When DynamoTestCluster's four vLLM workers were force-killed and its network, pool Frontend and Relay stayed up, the Global Frontend stopped routing to the pool within about 1 s, and users saw one failed attempt. The run had 3,000 conversations, 48 at a time, about 18,100 requests.

|  | Network cut | Workers killed |
| --- | --- | --- |
| Global Frontend stops routing to the pool | About +61 s, when the old Relay died | About +1 s |
| GDS drops the pool | +76 s | +16 s |
| Failed attempts | 92 (39 turns, 1–3 retries each) | 1 (404 "Model not found" at the kill; retry succeeded in about 2 s) |
| Conversations lost | 0 | 0 |
| Pool serving again | 6 s after the network returned | +95 s, once replacement workers started (GDS listed it at +91 s) |
| DynamoTestCluster's share before / after | 15% / 14% | 14% / 15% |

The difference is the Relay. With the workers gone but the Relay alive, it reports the pool unready at once. In the network cut, the old Relay ignores SIGTERM and keeps reporting the pool healthy for its 60 s grace period, so the Global Frontend keeps sending turns it cannot deliver.

The 12 requests streaming from the remote pool at the kill all finished with their full 150 tokens. They last 0.3–2.3 s, and a forced pod delete likely still let them finish, so this does not show that long generations survive a hard crash. A local network drop on the test machine cut the log streams about 30 s in, so per-request pool attribution is incomplete; these figures come from the Global Frontend's counters and the in-cluster watcher, which are complete. This is one run.

## Global Frontend HA

Two Global Frontend replicas behind one Service keep sessions sticky only with a shared affinity store: with the default in-memory store, pool changes tripled. Deleting a replica under load cost 3 failed attempts, all from its replacement.

**Setup.** Replicas `gf-a` and `gf-b` run on separate nodes behind the in-cluster `global-frontend` Service, which spreads the client's connections across them at random. Each replica registers its own Relay-facing URL with GDS, so each needs its own LoadBalancer (`4.253.8.215` and `20.164.103.34`); every Relay attaches to both. The shared store is DynamoDB Local (in-memory) in the cluster, used through `--affinity-store dynamodb` and `--affinity-ddb-endpoint`. Runs used the multi-turn workload with 480 conversations, 48 at a time, two runs per setup.

| Setup | Pool changes per 100 turns | Follow-up cache hit | Prefill computed per conversation |
| --- | --- | --- | --- |
| 1 replica (medium-load runs above) | 8–13 | 85–88% | About 6.5k tokens |
| 2 replicas, in-memory store | 34–40 | 78–80% | 8.0–8.6k tokens |
| 2 replicas, DynamoDB store | 18–27 | 81–84% | 7.0–7.8k tokens |
| 2 replicas, DynamoDB store, no store errors (1,000 conversations) | 14.6 | 84% | 6.9k tokens |

- **The in-memory store is per replica.** Each replica created a binding for nearly every conversation (about 470 of 480 each), so a conversation's turns were placed independently by whichever replica received them.
- **DynamoDB makes the bindings shared.** The two replicas made about one create per conversation between them (469–476 for 480).
- **Store errors open the circuit breaker.** DynamoDB Local answered in about 2.4 ms at p50 and 7 ms at p99, but bursts of calls missed the 20 ms budget or failed. Five failures in a row skip the store for 5 s, so 310–604 requests per run were routed without affinity. In a run with no store errors, two replicas were as sticky as one. Real DynamoDB may not show these bursts; not tested.

**Replica deleted under load.** With the DynamoDB store and 1,000 conversations, `gf-b`'s pod was deleted 64 s in. Its in-flight requests finished during its graceful shutdown and the client saw no error from it. Its replacement reported ready 5 s later and returned 404 `model Qwen/Qwen3-0.6B is not served` to 3 requests over the next 0.2 s, because its Relays had not attached yet. The client retried them, but most clients do not retry a 404. The readiness probe is `/live` because `/health` would keep a replica from registering with GDS, which Relays need in order to find it.

The only shared store the Global Frontend supports is DynamoDB, which Azure does not offer. A Cosmos DB backend is requested in [#20251](https://github.com/ai-dynamo/dynamo/issues/20251).

## Issues found and workarounds

Seven issues remain open, six have workarounds in place, and three were resolved during the test.

| Issue | Area | Status | Workaround or effect |
| --- | --- | --- | --- |
| Capacity counted twice (prefill + decode) ([#20201](https://github.com/ai-dynamo/dynamo/issues/20201); fix in [PR #20247](https://github.com/ai-dynamo/dynamo/pull/20247)) | Dynamo | Open | None; pools look half as full, so spill to the other cluster comes late |
| No published Global Frontend or GDS images ([#20203](https://github.com/ai-dynamo/dynamo/issues/20203)) | Dynamo | Open | Built from source into a private registry; both can run only on Dyn-Bench |
| No occupancy metric in the Global Frontend ([#20204](https://github.com/ai-dynamo/dynamo/issues/20204)) | Dynamo | Open | Query a PoolRelay with `grpcurl` |
| Relay attach errors omit the cause ([#20202](https://github.com/ai-dynamo/dynamo/issues/20202)) | Dynamo | Open | Test the connection by hand |
| PoolRelay ignores SIGTERM ([#20250](https://github.com/ai-dynamo/dynamo/issues/20250)) | Dynamo | Open | A stopped Relay runs until killed at its 60 s grace period and keeps its pool routable; in the network-cut test the Global Frontend kept routing to the cut-off pool for about 61 s |
| No Azure-native shared affinity store ([#20251](https://github.com/ai-dynamo/dynamo/issues/20251)) | Dynamo | Open | More than one Global Frontend replica needs DynamoDB to keep sessions sticky; this setup uses DynamoDB Local, which is for testing only |
| A pool's load went unknown after hours idle | Dynamo | Open | Seen once: after 4.5 hours idle, DynamoTestCluster's Relay reported no serving-load publishers for about 90 s, and the pool got 0–1% of traffic. Keep a trickle of requests on it before tests |
| One GDS replica (in-memory) and one Global Frontend replica | Setup | Open | A restart drops registrations for about 5–15 s |
| Cross-region traffic is plaintext | Setup | Open | Source-IP allowlists only |
| Dyn-Bench `nodepool1` shows provisioning state Failed | Cluster | Open | Nodes Ready; reconcile with `az aks update` |
| NIXL's UCX backend hangs on NC-series H100 (no InfiniBand) | Cluster | Worked around | LIBFABRIC over TCP, KV staged in host memory; slower |
| NIXL stalls on Dyn-Bench without the RDMA device | Cluster | Worked around | `rdma/hca_shared_devices_a: 1` and `UCX_TLS=rc,cuda_copy` |
| Hugging Face downloads crawl on DynamoTestCluster | Cluster | Worked around | Model copied through an in-cluster relay; lost if that pod restarts. It restarted on Dec 6 and the remote pool was down about 40 hours until the copy was redone |
| LoadBalancer allowlist blocks in-cluster callers | Cluster | Worked around | Allow the VNet range `10.224.0.0/12` |
| No VNet peering (both VNets `10.224.0.0/12`) | Cluster | Worked around | Public LoadBalancers that accept only listed IPs |
| vLLM disaggregated serving needs `--kv-transfer-config`; `nvext.ignore_eos` rejected; `:latest` images need `runtimeVersionOverride` | Dynamo | Worked around | Set each explicitly; use top-level `ignore_eos` |
| Manual PoolRelay with `DYN_NAMESPACE=relay` drops Frontend load | Dynamo (docs) | Resolved | Operator `DynamoPoolRelay` sets the right namespace |
| A `--watch-all` Relay merges pools in one namespace | Dynamo | Resolved | One `DynamoPoolRelay` per DGD |
| Dyn-Bench LoadBalancers stuck pending (orphaned `gpuh100pool` NICs) | Cluster | Resolved | Deleted the stopped pool and its two NICs |

## Recommendations

The design works as drawn. The changes below would make it easier to deploy and to trust under load.

1. **Fix the PoolRelay manual manifest.** Set `DYN_NAMESPACE` to the DGD's Dynamo namespace, and say why: the Frontend's load is credited only when it lands in the Relay's namespace. Better still, have the Relay warn when it sees Frontend load it can't attribute.
2. **Count disaggregated capacity per role.** Fixed in [PR #20247](https://github.com/ai-dynamo/dynamo/pull/20247) (in review): a pool's capacity is the smaller of its prefill and decode totals, with roles read from the Relay catalog. At medium load it makes sessions spill to the remote pool earlier, as intended (see Multi-turn sessions).
3. **Export what affinity routes on.** For example `dynamo_global_frontend_pool_occupancy{pool,kind="slots|kv"}` and a "load known" gauge per pool, so spill decisions can be checked on a dashboard ([#20204](https://github.com/ai-dynamo/dynamo/issues/20204)).
4. **Publish Global Frontend and GDS images** next to the other nightly images, and add a Kubernetes example with push mode and GDS ([#20203](https://github.com/ai-dynamo/dynamo/issues/20203)).
5. **Include the cause in the Relay's attach errors** (connection refused, timeout, TLS, protocol; [#20202](https://github.com/ai-dynamo/dynamo/issues/20202)).
6. **NIXL on clusters without RDMA:** reproduce the UCX `create_backend` hang on NC-series H100 VMs, and document the LIBFABRIC-over-TCP fallback.
7. **Next tests on this setup:** a GDS restart, two Global Frontend replicas (one per region, as in the design), DynamoDB-backed stores, and steady mixed traffic.
