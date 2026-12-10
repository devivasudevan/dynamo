# Global Router at scale: 100 simulated pools across five AKS regions

2026-12-10 · Devi

## Summary

Dynamo's Global Router routed 100 simulated pools across five Azure regions without herding or churn until the fleet itself ran out of capacity. We ran 100 disaggregated pools (6,336 request slots) in five AKS clusters behind eight Global Frontend replicas in four regions. Each run sent up to 37,125 multi-turn conversations (about 225,000 requests).

- **Below saturation, affinity routing works as designed.** Up to 1.0 concurrent conversation per local slot, 96–100% of requests were served in the region they entered. Sessions moved pool on at most 2.4 of every 100 follow-up turns, and prefix-cache hits held at 75–78%.
- **At saturation, sessions move and spill.** At 1.2 conversations per slot the fleet hit its ceiling of about 1,250 completed requests a second, set by the simulators' CPU. Sessions then moved on 18–31 of every 100 follow-ups, cache hits fell to 60%, and spill piled onto DynamoTestCluster's 3 pools at up to 223% of their slots.
- **The herding reported earlier was a simulator bug.** fake-sglang counted its evictable prefix cache as used KV, so an idle pool looked half full to the Global Frontend. With that fixed, the same 0.8 load ran at 0–0.2 moves per 100 follow-ups and 78% cache hits, against 52–83 moves and 34–43% before.

To raise upstream: one Global Frontend bug (the affinity store can't recover once its connections drop), the fake-sglang fix, and a request for load metrics (#20204). Behaviour at saturation is worth a design note rather than a bug.

## Architecture

> _Diagram: Test fleet as of 2026-12-09 · 5 AKS clusters, 100 pools, 8 Global Frontend replicas (see the shared doc)._

In the diagram, solid blue arrows carry requests, dashed lines carry load reports, and dotted lines carry discovery registrations. VNet peering joins Dyn-Bench, East US, Australia East and Southeast Asia. DynamoTestCluster is reached over the internet.

## The fleet

The fleet has 100 pools, 396 simulated workers and 6,336 request slots in five clusters. Four of the clusters run a pair of Global Frontend replicas.

| Cluster | Azure region | Nodes | Pools | Slots | Global Frontend |
| --- | --- | --- | --- | --- | --- |
| Dyn-Bench (existing, shared) | South Africa North | CPU node pool `nodepool1` | 6 (5 standard, 1 small) | 352 | 2 replicas, GDS, DynamoDB Local |
| DynamoTestCluster (existing, shared) | Spain Central | `agentpool` plus spare CPU on GPU nodes | 3 (2 standard, 1 small) | 160 | none |
| DynamoGR-EastUS (new) | East US | 4 × `Standard_D8ds_v6` | 30 (21 standard, 6 small, 3 large) | 1,920 | 2 replicas, DynamoDB Local |
| DynamoGR-AustraliaEast (new) | Australia East | 4 × `Standard_D8ds_v6` | 30 (21 standard, 6 small, 3 large) | 1,920 | 2 replicas, DynamoDB Local |
| DynamoGR-SoutheastAsia (new) | Southeast Asia | 4 × `Standard_D8ads_v7` | 31 (22 standard, 6 small, 3 large) | 1,984 | 2 replicas, DynamoDB Local |

**Pools.** Each pool is one DynamoGraphDeployment: a Dynamo Frontend with the KV-aware router, prefill and decode workers, and a `DynamoPoolRelay`.

| Shape | Prefill workers | Decode workers | Slots the Global Frontend counts |
| --- | --- | --- | --- |
| Small | 1 | 1 | 32 |
| Standard | 2 | 2 | 64 |
| Large | 4 | 4 | 128 |

A pool's slots are min(prefill, decode) workers × 32. That's how the Global Frontend build with [#20247](https://github.com/ai-dynamo/dynamo/pull/20247) counts capacity.

**Simulated workers.** The workers run [fake-sglang](https://github.com/sansri61/fake-sglang) (commit `4360e3e`), a CPU-only SGLang simulator:

- H200 timing profile; each worker models one 8-GPU H200 instance with `--max-running-requests 32`.
- Model name `fake-qwen3-0.6b`.
- The image is `dynamo-fake-sglang:dyn20261204-fs4360e3e-shim1-kvfix`: the Dynamo 1.8 nightly planner image plus blake3, four API shims, and a fix so reported KV use leaves out the evictable prefix cache (finding 1).
- A worker under load uses 0.1–0.2 vCPU, so a standard pool needs about 0.8 vCPU of requests.

**Global Frontend.** Each replica runs `dynamo-global-frontend:capfix`, built from `main` plus #20247:

- `--router-policy=affinity` with the default `--headroom-factor 2`, and `--region` set to its cluster.
- Relay push mode: every PoolRelay pushes its pool's load to each replica's relay-view port (50051) through that replica's own public LoadBalancer.
- Replicas and Relays register with one in-memory Global Discovery Service (GDS) in Dyn-Bench, with 15 s leases.
- Each region's pair shares a DynamoDB Local affinity store, addressed by its Service ClusterIP (see Findings).

**Operator.** Every cluster runs the Dynamo operator Helm chart `dynamo-platform-nightly` `1.8.0-dev.20261204.gb5e3bc6`.

## Azure setup

Each new cluster is set up the same way, with workarounds for four Azure obstacles:

- AKS 1.35, Azure CNI overlay (pods on 10.244.0.0/16), in its own VNet: East US 10.40.0.0/16, Australia East 10.41.0.0/16, Southeast Asia 10.42.0.0/16.
- Attached to the `dynamobench` registry, so it needs no pull secret.
- Global VNet peering joins the three new VNets to each other and to Dyn-Bench's VNet. DynamoTestCluster isn't peered: it uses the same 10.224.0.0/12 range as Dyn-Bench, so it reaches everything over allowlisted public LoadBalancers.

| Obstacle | Effect | Workaround |
| --- | --- | --- |
| VM sizes restricted per region | `Standard_D8ds_v5` isn't allowed in East US. In Southeast Asia every Intel 8-vCPU size and every AMD v5/v6 size is `NotAvailableForSubscription`. | `Standard_D8ds_v6` in East US and Australia East, `Standard_D8ads_v7` in Southeast Asia |
| Internal LoadBalancers fail | A cluster identity needs Network Contributor on its own VNet to create one, and our account can't assign roles. | Pool Frontends and Global Frontend relay ports use public LoadBalancers. Their allowlists hold the five clusters' egress IPs plus the local VNet and pod ranges. |
| Policy attaches an empty network security group to new subnets | Blocks all inbound internet traffic. In Southeast Asia it was attached hours after the cluster came up, breaking cross-region traffic mid-test. | Rule `allow-global-router-regions` on each new subnet's group: TCP 50051 and 8000 from the five egress IPs |
| In-cluster callers keep pod source IPs | A pod calling its own cluster's LoadBalancer IP goes through kube-proxy, not Azure, with its pod IP as the source. | Allowlists include the VNet and pod ranges |

| Cluster | Egress IP (allowlisted everywhere) |
| --- | --- |
| Dyn-Bench | 102.133.136.170 |
| DynamoTestCluster | 70.156.184.182 |
| East US | 57.152.99.8 |
| Australia East | 20.92.173.189 |
| Southeast Asia | 20.184.59.140 |

## Load test method

Each run drives multi-turn chat from client pods in all four Global Frontend regions, each through its own region's `global-frontend` Service. Load is sized in concurrent conversations per local slot.

**Workload** (the same in every run):

- Turn 1 sends a 1,000-word system prompt shared by every conversation, plus a 3,000-word document unique to the conversation.
- Follow-up turns add 100 words. Every turn resends the full history, so each prompt extends the previous one.
- 4–8 turns per conversation, 150 output tokens per turn (`ignore_eos`), exponential think time with a 1 s mean.
- Every request carries `x-dynamo-session-id`.

**Client:**

- Python, standard library only, at most 150 concurrent conversations per pod (`python:3.12-slim`), sessions ramped in over about 30 s.
- Each region runs 5× its concurrency in conversations.
- A request fails on a 30 s timeout, a non-200 status, or a 200 whose stream carries an error event or no tokens. The turn is then retried up to 3 times, 2 s apart.

**Measured:**

- Client: one record per request, with status and time to first token.
- Every replica, before and after each run: request counters by pool, pool region and status; affinity counters; selection and store overhead.
- Every replica, every 15 s during the run: requests in flight per pool.
- All 198 prefill workers: the simulator's prefix-cache query and hit counters. The simulator's `cached_tokens` field reports the whole prompt, so it isn't used.

Before each run, each region's DynamoDB Local store is reset to an empty table.

| Run | Dyn-Bench | East US | Australia East | Southeast Asia | Per local slot | Nodes per new region |
| --- | --- | --- | --- | --- | --- | --- |
| even-high-kvfix | 280 | 1,540 | 1,540 | 1,590 | 0.8 | 4 |
| high-1.0-hr | 350 | 1,925 | 1,925 | 1,988 | 1.0 | 8 |
| high-1.2-hr | 420 | 2,310 | 2,310 | 2,385 | 1.2 | 8 |
| high-1.2-kvfix | 420 | 2,310 | 2,310 | 2,385 | 1.2 | 4 |

The figures are concurrent conversations from each region. Every run uses the patched simulator (see Simulated workers) and the default headroom factor 2. In the two -hr runs, each new region had a temporary second node pool of 4 × Standard_D8ds_v6. It held about half the region's pools and all its client pods.

Earlier runs on the unpatched simulator are superseded and not reported here: even-low, even-high-2, even-high-hf2b, even-high-hf4, hot-eastus, db-only-low and db-only-high. Their raw data is kept with the rest.

**Round trips.** These are TCP connect times from each Global Frontend region to that region's sample of pool Frontends, which is what the Global Frontend uses to order regions.

| From \ to (ms) | Dyn-Bench | DynamoTestCluster | East US | Australia East | Southeast Asia |
| --- | --- | --- | --- | --- | --- |
| Dyn-Bench | 2 | 146 | 227 | 334 | 185 |
| East US | 223 | 83 | 3 | 201 | 232 |
| Australia East | 331 | 260 | 210 | 2 | 102 |
| Southeast Asia | 184 | 159 | 231 | 103 | 2 |

## Results

Up to 1.0 conversations per slot the fleet stayed local with almost no moves. At 1.2 it saturated, and moves, spill and latency rose together. The worst run lost 7 of 37,125 conversations.

| Run | Conversations | Requests | Failed attempts | Conversations lost | Served in entry region | Moves per 100 follow-ups | Cache hit | Follow-up TTFT p50 / p90 / p99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| even-high-kvfix (0.8) | 24,750 | 149,176 | 0 | 0 | 99.5–99.9% | 0–0.2 | 78% | 132 ms / 704 ms / 3.8 s |
| high-1.0-hr (1.0) | 30,940 | 186,070 | 0 | 0 | 96–98% | 1.2–2.4 | 75% | 135 ms / 1.8 s / 5.9 s |
| high-1.2-hr (1.2) | 37,125 | 223,553 | 368 (0.16%) | 0 | 71–87% | 18–31 | 60% | 966 ms / 8.1 s / 19.2 s |
| high-1.2-kvfix (1.2, 4 nodes) | 37,125 | 225,333 | 2,173 (0.96%) | 7 | 77–83% | 24–32 | 54% | 1.7 s / 9.4 s / 23.4 s |

Ranges are across the four Global Frontend regions. Failed attempts were client timeouts at 30 s and the simulator's in-stream 504 ("Request deadline exceeded"). The Global Frontend's own overhead stayed at 2–7 ms mean selection time and 2–7 ms mean affinity-store time per request.

### Throughput ceiling

The fleet tops out at about 1,250 completed requests a second, and the simulators' CPU sets that limit. Doubling the new regions' nodes raised the ceiling from about 930. At 1.2 conversations per slot, regions went from about 65% to 100% of their slots within 30 s, then stayed full for about 90 s.

| Run | Peak completed requests/s | Region occupancy at its peak sample | Pools over 100% at some point | Fullest pool | New-region node CPU, mean |
| --- | --- | --- | --- | --- | --- |
| even-high-kvfix | 920 | 11–30% | 0 | 59% | 54–90% |
| high-1.0-hr | 1,240 | 41–48% | 2 (32-slot pools) | 150% | 38–82% |
| high-1.2-hr | 1,250, then 800–900 | 98–223% | 74 | 336% | 56–97% |
| high-1.2-kvfix | 930, then 750–850 | 106–240% | 76 | 591% | 86–100% |

Occupancy is requests in flight over slots, sampled every 15 s. In the full samples of the 1.2 runs, almost no pool was under 50% of its slots. So the overfill was the whole fleet saturating, not some pools herding while others sat idle.

### Where requests were served

Below saturation, 96–100% of requests stayed in their entry region. In high-1.2-hr, each region served 71–87% itself (row = where the request entered):

| Entered \ served in | Dyn-Bench | DynamoTestCluster | East US | Australia East | Southeast Asia |
| --- | --- | --- | --- | --- | --- |
| Dyn-Bench | 86.1% | 4.3% | 2.0% | 1.4% | 6.1% |
| East US | 0.9% | 2.7% | 87.1% | 4.0% | 5.4% |
| Australia East | 1.4% | 1.0% | 9.3% | 81.2% | 7.1% |
| Southeast Asia | 3.6% | 1.9% | 12.2% | 11.7% | 70.7% |

With every region full, spill went to whichever pool had spare capacity in the latest load report, not strictly in round-trip order. Southeast Asia sent more to East US (231 ms) than to Australia East (103 ms). DynamoTestCluster has no local traffic and 160 slots, and it peaked at 223% of them.

## Findings and issues

One Global Frontend bug is ready to file, plus a simulator fix and a metrics request. The herding bug drafted earlier was a simulator artifact and is withdrawn. The Global Frontend code involved is unchanged on main at 524ef82f76 (2026-12-09).

| # | Type | Issue | Evidence | Status |
| --- | --- | --- | --- | --- |
| 1 | Bug, fake-sglang | The simulator counts its evictable prefix cache as used KV | An idle prefill worker with 3.97M cached tokens reported 99.99% KV used | Fixed locally; patch ready for upstream |
| 2 | Bug, Global Frontend | DynamoDB affinity can't recover under load once its connections drop | A replica failed every store probe for 10+ minutes while the store answered in 1–2 ms | Draft ready |
| 3 | Feature | Export the per-pool load and region round trips that routing uses | Finding 1 took a custom gRPC client reading the Relays to diagnose | Comment on #20204 |
| 4 | Design note | Forced moves and converging spill at saturation | 18–31 moves per 100 follow-ups at 1.2 load; DynamoTestCluster at 223% | For discussion |
| — | Withdrawn | Affinity herding and churn | Gone with the simulator fixed | Don't file |

**1. Simulator KV reporting.** fake-sglang reports used KV as every block holding content, including cached blocks no request references.

- Prefill caches fill over a few runs and stay full. A full prefill worker reports about 100% used and its decode partner 0%, so an idle pool reads 50% at the Global Frontend.
- Under load the Global Frontend scales KV use by in-flight over generating requests, so a busy pool soon read over 60%. At the default headroom factor 2, its sessions then moved to any pool under 20%.
- Only recently restarted pools, with near-empty caches, read under 20%. They drew sessions from every replica at once, which looked like herding, and from far regions, which looked like a spill-order bug.

The fix counts only blocks that requests hold, which as far as we know matches SGLang's own `num_used_tokens`. Same load, same fleet, before and after:

| Run (0.8 per slot) | Simulator | Moves per 100 follow-ups | Cache hit | Pools over 100% at some point | Served in entry region |
| --- | --- | --- | --- | --- | --- |
| even-high-2 | unpatched | 61–76 | 36% | 88 | 87% |
| even-high-kvfix | patched | 0–0.2 | 78% | 0 | 99.5–99.9% |

Emptying Dyn-Bench's prefill caches had the same effect on the old image: Dyn-Bench alone at 0.4 per slot went from 28 moves per 100 follow-ups and 32–47% of requests in Australia to 0 moves and 100% local. The same test on Australia's crowded nodes showed CPU was not the cause: 0.3 moves per 100, at 54–77% mean CPU.

**2. Affinity store recovery.** The DynamoDB client uses the 20 ms affinity budget as both its operation and attempt timeout. So a new connection must fit inside 20 ms, and a call that runs out of time drops the connection it was opening.

- In Kubernetes, resolving `ddb.gr-test.svc.cluster.local` alone took about 25 ms, because `ndots:5` walks every search domain first.
- After DynamoDB Local restarted, almost every breaker probe timed out. When one succeeded, the burst of requests behind it each needed a new connection, timed out, and reopened the breaker.
- Pointing the endpoint at the Service ClusterIP took DNS out of the path: store errors fell from about 2,700 to 7 and the cache hit rate rose from 44% to 81% on the same workload. All runs in this doc use the ClusterIP.
- Real DynamoDB adds a TLS handshake to every new connection, so the same may happen there; that wasn't measured.

**3. Load visibility.** The Global Frontend exposes no per-pool load or measured region round trips. Finding 1 was found only by reading each Relay's load windows with a custom gRPC client (`relay-grpc/kv_summary.py`). The per-pool occupancy metrics proposed in #20204, plus round-trip gauges, would have shown idle pools reading 50% directly.

**4. Behaviour at saturation.** Two effects appear once the fleet is full. Both runs that showed them were CPU-bound, so their size is uncertain.

- **Forced moves.** When a session's pool is full, the move threshold drops to 0 and the session moves to any pool with spare capacity, whatever the headroom factor. At saturation that pool is nearly full too, so the move costs the prefix cache without relieving load. In high-1.2-hr, cache hits fell from 75% to 60%, and throughput fell from 1,250 to about 850 completed requests a second after the first minute.
- **Converging spill.** Every region's replicas see the same pools with spare capacity in the latest report. DynamoTestCluster, with no local traffic and 3 pools, peaked at 223% of its slots while the regions spilling into it were at about 100%.

A move rule with an absolute margin, or a minimum number of turns between moves, and spreading spill across qualifying pools would address both.

**What works.** No run below saturation failed a request. The Global Frontend's overhead stayed under 7 ms per request, and sessions stayed on their pool.

Issue draft: `writeup/issues/8-affinity-store-cold-connection-budget.md` (2). Simulator patch: `fake-fleet/fake-sglang-kv-usage-excludes-evictable.patch` (1). Both are under `~/dyn-bench-rig/global-router/`. Draft 9 (herding) is withdrawn.

## Caveats and next steps

The workers are simulated and the affinity store is a local stand-in, so absolute latencies aren't production numbers. Comparisons between runs on the same simulator hold.

- **Simulated workers.** fake-sglang models H200 timing and a prefix cache on CPU. Its decode workers wait at most 30 s for prefill's KV, then fail the request in-stream with a 504 after an HTTP 200. Its KV reports were wrong before the fix in finding 1.
- **CPU sets the ceiling.** The simulators' CPU use grows with load. At 1.2 conversations per slot, the new regions' nodes ran at 56–100% mean CPU even with 8 nodes. The fleet saturated near 1,250 completed requests a second, below its simulated GPU capacity, so occupancy jumped from about 65% to 100% too fast to test herding in between.
- **DynamoDB Local saturates on busy nodes.** East US logged 12,802 store errors in high-1.2-kvfix and 1,589 in high-1.2-hr. A managed store, DynamoDB or Cosmos DB (#20251), would remove this.
- **The store endpoint is a workaround.** Every region's Global Frontends reach DynamoDB Local by Service ClusterIP instead of its DNS name (finding 2).
- **One GDS replica.** Discovery is a single in-memory GDS in Dyn-Bench: a single point of failure for the whole fleet, and not tested here.
- **Coarse occupancy.** In-flight counts are sampled every 15 s, so short peaks can be missed. A slot count doesn't capture prefill queueing.
- **Uneven regions.** DynamoTestCluster has no Global Frontend and only 160 slots. Dyn-Bench's pools run on a shared cluster with other teams' workloads.

Next steps:

- File finding 2, send the fake-sglang patch upstream, and comment on #20204 asking for load and round-trip metrics.
- Test the 60–100% occupancy range on a fleet limited by its simulated GPUs rather than CPU, or on real GPUs.
- Repeat the saturation runs with a managed affinity store.

## Reproducing it

The scripts, manifests and raw data are kept under `~/dyn-bench-rig/global-router/fake-fleet/` on the rig workstation.

| Script | What it does |
| --- | --- |
| `scripts/gen_fake_pool.py` | Renders a pool's DynamoGraphDeployment, its Frontend LoadBalancer and its `DynamoPoolRelay` for a cluster |
| `scripts/deploy_region_pools.sh` | Deploys a numbered batch of pools in a region, waits for their LoadBalancers, applies their Relays, then waits for them to appear in GDS |
| `scripts/add_egress.sh` | Adds a new region's egress IP to every LoadBalancer that admits the Global Frontend regions |
| `multi-region/mr_run.sh` | One run: checks the fleet, resets the stores, starts client pods per region, snapshots counters and samples in-flight requests |
| `multi-region/mr_snap.py` | Snapshots all 8 replicas and 198 prefill workers through the Kubernetes API |
| `multi-region/mr_analyze.py` | Prints per-run client results, placement, occupancy, affinity and cache figures |
| `multi-region/set_headroom.sh` | Sets or clears `--headroom-factor` on all 8 replicas |
| `multi-region/mt.py` | The multi-turn client |
| `multi-region/even_high_kvfix.sh` | One run at given per-region loads, with CPU sampling in all five clusters, then the analysis |
| `multi-region/set_image.sh` | Points every fake pool in a cluster at another simulator image tag and waits until all are Ready |
| `multi-region/split_headroom.sh` | Pins about half of each new region's pools to a node pool named headroom, or back to system |
| `multi-region/relay-grpc/kv_summary.py` | Reads one Relay's KV and serving-load windows over gRPC (port 5561), as the Global Frontend sees them |
| `fake-sglang-kv-usage-excludes-evictable.patch` | The simulator fix and its regression test; `image-kvfix/` holds the patched source and Dockerfile |

Raw data for every run, including the superseded ones, is in `multi-region/runs/`, with each run's `analysis.txt` beside the four runs above; earlier analyses are in `multi-region/analysis*.txt`. Region manifests are in `regions/`.

**Running cost.** Still running:

- 12 `D8`-series CPU nodes in the three new clusters;
- about 75 public IPs;
- the H100 node in Dyn-Bench, at about $100 an hour.

**Teardown:**

1. Delete the resource groups `dynamo-gr-eastus`, `dynamo-gr-australiaeast` and `dynamo-gr-southeastasia`.
2. Delete the peerings `to-gr-eastus`, `to-gr-australiaeast` and `to-gr-southeastasia` on Dyn-Bench's VNet.
3. Remove the fake pools, Relays, Global Frontends, GDS and DynamoDB Local from namespace `gr-test` on Dyn-Bench and DynamoTestCluster.
4. Follow `~/dyn-bench-rig/RESTORE-NOTES.txt` to restore Dyn-Bench's other workloads and stop the H100 node.
