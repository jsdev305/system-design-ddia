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

## Takeaway

Measure demand and performance separately. Identify the bottleneck, then decide whether to add capacity, reduce unnecessary work or redistribute computation. Optimize for meaningful user-facing performance objectives rather than averages alone.

## Remaining topics

- Tail latency amplification and measurement pitfalls
- Vertical vs. horizontal scaling
- Elasticity, stateful vs. stateless services and scaling trade-offs

## References

- Martin Kleppmann, *Designing Data-Intensive Applications* (2017), Chapter 1, Scalability, pp. 10–16.
- ComeShare, *Designing Data-Intensive Application Reading Notes V2*, Chapter 1, pp. 1–3 (supplementary guide).

The original book and third-party notes are not redistributed here.
