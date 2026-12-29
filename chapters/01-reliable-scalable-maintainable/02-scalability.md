# 1.2 Scalability

> Study notes inspired by Martin Kleppmann, *Designing Data-Intensive Applications*, first edition, Chapter 1, pp. 10–16. Examples and diagrams are illustrative unless identified as historical figures from the book.

## Scalability and load parameters

Scalability is the ability to cope with increasing load while meeting performance requirements. It is not a binary property: a system must be evaluated against particular workloads and growth patterns.

| System | Useful load parameters |
| --- | --- |
| HTTP API | Incoming requests per second, concurrent requests, mix of endpoints |
| Database | Read/write ratio, transaction rate, dataset size |
| Chat application | Simultaneously active users |
| Cache | Hit rate and lookup volume |
| Social network | Follower distribution and posting frequency |
| Stream processor | Incoming messages per second, message size |
| CSV import | File size, records per import, import frequency |

Two applications receiving 1,000 requests/sec can have very different requirements. One may receive 950 reads and 50 writes, while the other receives 100 reads and 900 writes. Caching or read replicas may help the former; transaction optimization, batching or partitioning may help the latter. Measure the actual bottleneck before choosing a solution.

## Cache hit rate

A cache hit means the requested entry is available; a miss means it is not. Hit rate is a measured value, not a configured target.

```text
hit rate = hits / total cache lookups × 100%
```

Assume 1,000 read requests/sec, each performing one cache lookup, with one database query per miss:

| Hit rate | Database queries/sec |
| ---: | ---: |
| 0% | 1,000 |
| 50% | 500 |
| 90% | 100 |
| 99% | 10 |
| 100% | 0 |

Increasing the hit rate from 90% to 99% reduces the modeled database read load tenfold. A high hit rate does not guarantee correct or fresh data.

### Cache-aside and expiration

```mermaid
flowchart TD
    A[Read request] --> B{Entry in cache?}
    B -->|Hit| C[Return cached data]
    B -->|Miss| D[Fetch from source of truth]
    D --> E[Populate cache with TTL]
    E --> F[Return data]
```

With a ten-minute time to live (TTL), an entry populated at 12:00 expires at 12:10. In a lazy cache-aside strategy, the next request fetches the data from the source and repopulates the cache; expiration alone does not trigger a fetch. An entry can become stale before expiry if the underlying data changes.

Misses can result from a cold cache, expiry, invalidation, eviction due to capacity constraints, or previously unseen keys. Prewarming and proactive refresh can reduce misses but add work and complexity.

### Caching trade-offs (practical extension)

- Read frequency, retrieval cost and freshness requirements determine whether caching is worthwhile, even for static data.
- Additional dependencies introduce costs, failure modes and synchronization challenges.
- Protect sensitive data, enforce access controls and tenant isolation, and avoid cache poisoning and unintended retention.
- A popular key expiring during a traffic spike can trigger a cache stampede: many requests attempt to fetch the same data. Request coalescing and coordinated refresh can reduce duplicate queries. TTL jitter can spread expiration of different keys over time.
- For operations requiring authoritative financial data, enforce correctness at the source of truth rather than relying on an unverified cached value.

## Fan-out: when to perform work

Fan-out is the multiplication of downstream work resulting from one incoming operation.

DDIA uses Twitter's historical architecture (November 2012): approximately 4,600 published tweets/sec on average, 300,000 timeline reads/sec and 75 recipients per tweet on average. These are historical figures, not a description of the current platform.

### Fan-out on read (lazy computation)

Store posts at publication time. When a user opens their timeline, retrieve posts from the accounts they follow, merge and sort them.

```mermaid
flowchart TD
    A[Alice posts] --> M[Retrieve and merge on request]
    B[Bob posts] --> M
    C[Charlie posts] --> M
    M --> T[User timeline]
```

This avoids preparing timelines that are never requested, but repeated reads can be expensive. The posts already exist; it is the personalized timeline that is assembled on demand.

### Fan-out on write (eager computation)

When a user publishes a post, update the precomputed timelines of their followers. Timeline reads are cheaper because the work has already been done.

```mermaid
flowchart TD
    P[Publish one post] --> F[Find followers]
    F --> A[Timeline A]
    F --> B[Timeline B]
    F --> C[Timeline C]
```

At the historical workload, 4,600 posts/sec × 75 recipients = 345,000 timeline updates/sec. One account with 30 million followers could generate 30 million updates for one post. The average follower count alone hides extreme cases.

### Hybrid approach

Precompute timelines for ordinary accounts, but retrieve posts from accounts with exceptionally large audiences when the timeline is read. Merge the two result sets.

| Aspect | Fan-out on read | Fan-out on write |
| --- | --- | --- |
| Posting cost | Lower | Higher |
| Reading cost | Higher | Lower |
| Extra timeline storage | Lower | Higher |
| Work for inactive users | Avoided on demand | Can be wasted |
| Computation | Lazy | Eager |

Actual costs depend on access patterns, batching, caching and implementation. A hybrid design uses the most suitable approach for different workloads.

## Describing performance

Two useful experiments:
1. Increase load while holding resources constant, and observe performance.
2. Increase load and determine how many resources are needed to preserve the required performance.

### Throughput

Throughput is the rate of completed work, for example requests/sec, transactions/sec, messages/sec or processed records/sec. Incoming load is not necessarily equal to completed throughput.

A CSV import with 100,000 records at a sustained 1,000 records/sec takes approximately 100 seconds, ignoring startup, skew and other overhead.

If a service sustains 1,000 completions/sec but receives 1,500 requests/sec, excess work accumulates at 500/sec unless the system rejects work or reduces arrivals. Under severe overload, even completed throughput can decline because of contention and resource exhaustion.

### Latency, service time and response time

In DDIA's terminology, latency is time spent waiting for service; in everyday engineering it may also refer to network delay or total end-to-end response time. Specify which measurement is meant.

| Measurement | Meaning |
| --- | --- |
| Queueing latency | Time waiting for an available resource |
| Service time | Time actively processing the request |
| HTTP response time | Time from sending the request until the client receives the response |
| User-perceived response time | Time from user action to visible result, including frontend overhead |

Example: queueing takes 30 ms and work takes 15 ms. Response time is 45 ms excluding network delay. If congestion raises the queue wait to 500 ms, response time becomes 515 ms even if the processing code has not slowed down.

An illustrative end-to-end request:

| Phase | Duration |
| --- | ---: |
| Incoming network | 20 ms |
| Queueing | 30 ms |
| Service time | 100 ms |
| Outgoing network | 20 ms |
| HTTP response time | 170 ms |
| Additional UI processing/rendering | 30 ms |
| User-perceived response time | 200 ms |

The example assumes the request starts immediately after the user action. In streaming scenarios, time to first byte and time to complete receipt are distinct metrics.

## Performance percentiles

Response times form a distribution. A percentile describes a threshold in that distribution rather than an average.

| Metric | Interpretation |
| --- | --- |
| P50 | Median; roughly half of requests are at or below this time |
| P90 | At least 90% are at or below this threshold |
| P95 | At least 95% are at or below this threshold |
| P99 | At least 99% are at or below this threshold |
| P99.9 | At least 99.9% are at or below this threshold |

The interpretations above use nearest-rank percentiles (rank = ceiling of p × sample size, where p is a fraction). Other quantile estimators may produce different values, especially for small samples or ties.

Example: 990 requests take 50 ms and 10 take 5,000 ms.

| Metric | Time |
| --- | ---: |
| Mean | 99.5 ms |
| P50 | 50 ms |
| P95 | 50 ms |
| P99 | 50 ms |
| P99.9 | 5,000 ms |

The mean hides the fact that 1% of requests took five seconds. Here even P99 hides that slow group; P99.9 reveals it. At one million requests per day, the slowest 0.1% represents 1,000 requests. Ties can mean fewer requests strictly exceed the percentile threshold.

High percentiles help analyze tail latency and the consistency of users' experience. Use client-side measurements when evaluating user-facing responsiveness, and compare percentiles over a defined period and workload.

## Tail latency amplification

When a request depends on several independent downstream calls run in parallel, and all responses are required, the slowest call determines the earliest possible completion time.

| Dashboard dependency | Response time |
| --- | ---: |
| Profile | 20 ms |
| Accounts | 35 ms |
| Settings | 15 ms |
| History | 850 ms |

The combined response takes at least 850 ms, excluding orchestration and network overhead. Sequential dependencies may instead add their durations.

If each call independently has a 1% chance of being slow relative to a defined threshold, the probability that at least one of N calls is slow is:

```text
P(at least one slow call) = 1 - (1 - 0.01)^N
```

| Parallel dependencies | Probability of at least one slow response |
| ---: | ---: |
| 1 | 1.0% |
| 5 | 4.9% |
| 10 | 9.6% |
| 50 | 39.5% |
| 100 | 63.4% |

Independence is an illustrative assumption, not a guarantee: shared databases, networks and resource pools can correlate failures and slowdowns. Measure the end-to-end request distribution; averaging individual service P99 values does not produce the overall P99. Also account for timeouts and failures rather than measuring only successful requests.

### Loading strategies: a practical UI example

Fetching data and deciding when to render are separate decisions.

| Strategy | Initial user experience | Resource trade-off |
| --- | --- | --- |
| Eager, blocking rendering | Wait for every required request | Preloads data that may never be viewed |
| Lazy loading | Fetch only the current tab | Later tabs may require another wait |
| Eager, progressive rendering | Render components as their data arrives | Background requests may still be unnecessary |
| Selective prefetching | Prioritize current content, anticipate likely next actions | Requires prediction and bounded background work |

For 10,000 page visits with five tabs, one request per tab and only the first tab viewed, eager loading would issue 50,000 requests versus 10,000 with lazy loading. That is 40,000 avoided requests under these assumptions.

Use independent loading and error states for optional components; do not render misleading or incomplete results when correctness requires all dependencies. Better perceived performance and reduced backend work are related but distinct goals.

## Vertical vs. horizontal scaling

| | Vertical (scale up) | Horizontal (scale out) |
| --- | --- | --- |
| Approach | Increase CPU, memory or other capacity per instance | Add instances and distribute work |
| Advantages | Often simpler to implement | Can expand capacity and improve fault tolerance |
| Limitations | Hardware limits; resizing may require downtime | Coordination, state sharing and operational complexity |
| Typical examples | Larger database VM | API replicas behind a load balancer |

An application handling 1,000 requests/sec per server might ideally handle 3,000 with three identical instances, but this assumes evenly distributed traffic, sufficient downstream capacity and no additional coordination overhead. Real scaling is rarely perfectly linear.

### Stateful and stateless application servers

A session stored only in Server A's memory is unavailable when a load balancer routes the next request to Server B. Externalizing session state lets any instance serve the request.

```mermaid
flowchart TD
    C[Client] --> LB[Load balancer]
    LB --> A[API instance A]
    LB --> B[API instance B]
    LB --> D[API instance C]
    A --> S[Shared session store]
    B --> S
    D --> S
```

| Option | Trade-off |
| --- | --- |
| Sticky sessions | Simple affinity, but instance failure can lose access to local sessions and traffic can become uneven |
| Shared session store (e.g., Redis) | Flexible routing, but introduces network latency, availability, security and durability requirements |
| Signed self-contained tokens | Can avoid a session lookup for some requests; expiration, revocation and stale authorization claims require careful design |

Stateless in this context means application instances do not depend on local durable user/session state between requests. It does not mean the whole system has no state.

A shared session store is not necessarily a cache: if it holds the authoritative session, eviction or data loss may log users out. Plan for its own failure modes, access controls and recovery. Redis internals and security deserve a separate study.

## Elasticity and autoscaling

- **Scalability:** ability to accommodate workload growth while meeting performance requirements.
- **Elasticity:** ability to expand and contract allocated capacity as demand changes.
- **Autoscaling:** automated adjustment of capacity using configured policies.

Elasticity can be achieved manually or automatically. Autoscaling is one mechanism for achieving it, subject to provisioning time, quotas, resource availability and configured limits.

```mermaid
flowchart TD
    M[Monitoring metrics] --> A[Autoscaler evaluates policy]
    A --> P[Provision or remove capacity]
    P --> H[Readiness checks for new instances]
    H --> L[Load balancer routes traffic to ready instances]
    L --> M
```

When scaling in, stop routing new requests to retiring instances and drain in-flight requests or workers before termination where possible.

### Target tracking example

Three identical servers operate at 90% average CPU utilization, with a target of 60%.

```text
desired instances = ceil(current instances × current utilization / target utilization)
                  = ceil(3 × 90 / 60)
                  = 5
```

If demand stays constant and CPU scales proportionally, five servers would operate at about 54% average utilization. Actual controllers vary and also account for unavailable metrics, instance readiness, stabilization, and min/max limits.

### Choosing scaling signals

| Signal | Example |
| --- | --- |
| CPU utilization | CPU-bound API |
| Request rate or concurrency | HTTP service with predictable per-request cost |
| Queue depth and message age | Asynchronous workers consuming a queue |
| Memory pressure | Memory-intensive workload |
| P95/P99 response time | User-facing performance degradation requiring diagnosis |

A metric may indicate a symptom rather than the root cause. Latency caused by a saturated database may worsen if the API tier adds more database connections.

### Preventing scaling oscillation

Scaling policies need boundaries and time-based safeguards. A single threshold that repeatedly triggers scale-out and scale-in as demand fluctuates can cause scaling flapping (thrashing).

Example policy, not a universal recommendation:

| Setting | Illustrative value |
| --- | --- |
| Scale out | CPU above 75% for 2 minutes |
| Scale in | CPU below 30% for 10 minutes |
| Minimum instances | 2 |
| Maximum instances | 20 |

Separate thresholds create a dead band (hysteresis). A cooldown limits repeated scaling actions while changes take effect; stabilization windows smooth recent recommendations or observations. Specific behavior varies by platform. Scale-in is often more conservative to avoid removing capacity during brief dips.

### Scaling strategies

- Threshold-based: act on configured thresholds.
- Target tracking: adjust capacity toward a desired metric value.
- Scheduled: prepare for known demand patterns.
- Predictive: forecast future demand and provision ahead of time.
- Event-driven: scale based on incoming work, such as queue backlog.

Autoscaling is not instant. New instances may need startup, configuration, connections, cache warming and readiness checks. Keep headroom for bursts, use bounded queues or backpressure for work that can wait, and shed excess requests when needed. Rate limiting, timeouts and graceful degradation may protect the service while additional capacity starts.

### Scale the actual bottleneck

Adding API replicas cannot automatically increase shared database throughput. It can increase connection pressure and make contention worse. Measure the constrained resource, limit concurrency, and consider query optimization, pooling, caching, batching or database scaling according to the workload.

## Economic denial of service (EDoS): a practical security extension

Demand metrics can be accurate while the underlying workload is illegitimate. An autoscaler may respond to abusive traffic as designed and increase costs even though the application remains available.

DDoS primarily threatens availability; economic denial of service (also called economic denial of sustainability) emphasizes the financial burden. These objectives may overlap.

Illustrative compute-only costs at $0.20 per instance-hour:

| Instances | Hourly cost | Cost for 24 hours at that capacity |
| ---: | ---: | ---: |
| 5 | $1 | $24 |
| 100 | $20 | $480 |

Other costs may include database requests, bandwidth, function invocations, storage, third-party APIs and telemetry.

### Defense in depth

```mermaid
flowchart TD
    T[Incoming traffic] --> W[Edge protection and WAF]
    W --> R[Gateway: quotas and rate limits]
    R --> L[Load balancer]
    L --> A[Application instances]
    A --> D[Downstream dependencies]
```

| Control | Goal |
| --- | --- |
| Edge protection and WAF | Filter suspicious requests early |
| Authentication, authorization, per-user or tenant quotas | Restrict access and bound resource consumption |
| Rate and concurrency limits | Protect expensive paths and shared resources |
| CDN and appropriate caching | Reduce unnecessary origin work |
| Scaling limits and downstream capacity limits | Prevent unrestricted resource growth |
| Load shedding and bounded queues | Keep essential work available during overload |
| Cost monitoring and budget alerts | Detect abnormal resource usage and spending |

Budget alerts are not necessarily hard spending caps. Capacity limits can protect costs but may reject legitimate requests during a surge. Traffic filtering introduces false positives (blocking legitimate users) and false negatives (allowing abuse).

A traffic spike alone does not prove malicious intent. Legitimate traffic can surge during a sale or major event. Combine resource controls with monitoring and business context rather than blindly trusting or rejecting all demand.

## Takeaway

Measure demand and performance separately. Identify the bottleneck, then decide whether to add capacity, reduce unnecessary work or redistribute computation. Optimize for meaningful user-facing performance objectives rather than averages alone.

A scalable system is not one that accepts unlimited work. It adapts to legitimate demand within correctness, reliability, security and cost constraints. Every new dependency introduces another failure mode to consider.

## Review questions

1. Why can a single slow dependency dominate the response time of a dashboard?
2. How does lazy loading differ from progressive rendering, and when is prefetching worthwhile?
3. Why can a locally stored session become a problem when adding application replicas?
4. How do scalability, elasticity and autoscaling differ?
5. Why use separate scale-in and scale-out thresholds?
6. What protects a service during a traffic spike while new instances start?
7. Why might adding API replicas worsen database performance?
8. Why is a high-volume traffic increase not necessarily evidence of an attack?
9. How could autoscaling increase costs even if availability remains high?
10. Why is a budget alert not equivalent to a hard resource limit?

## References

- Martin Kleppmann, *Designing Data-Intensive Applications* (2017), Chapter 1, Scalability, pp. 10–16.
- ComeShare, *Designing Data-Intensive Application Reading Notes V2*, Chapter 1, pp. 1–3 (supplementary guide).

The original book and third-party notes are not redistributed here.
