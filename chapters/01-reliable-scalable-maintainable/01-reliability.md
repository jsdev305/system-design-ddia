# 1.1 Reliability and fault tolerance

> Study notes inspired by Martin Kleppmann, *Designing Data-Intensive Applications*, first edition, Chapter 1, pp. 6–10. Practical examples and diagrams below are original illustrations and extensions of the reading.

## Reliability

A reliable system delivers correct behavior at an acceptable level of performance despite the faults it is designed to tolerate.

| Concept | Meaning |
| --- | --- |
| Fault | A component deviates from its expected behavior. |
| Failure | The system cannot deliver its required service. |
| Fault tolerance | The ability to continue delivering the required service despite specified faults. |
| Resilience | The ability to withstand disruption and recover. |

The goal is not to eliminate every fault, but to prevent faults from becoming system-wide failures.

## Hardware faults and redundancy

Disks, memory, machines, power supplies and network equipment can malfunction. Redundant components can take over when another component becomes unavailable.

```mermaid
flowchart TD
    C[Clients] --> L[Load balancer]
    L --> A[API instance A]
    L --> B[API instance B]
    L -. unhealthy .-> X[API instance C]
    A --> D[(Database)]
    B --> D
```

If C crashes, the load balancer can route new traffic to A and B, provided they have enough capacity. In-flight requests may still fail.

### Single points of failure and failure domains

The example still has a shared database and load balancing layer. Each may be a single point of failure unless its implementation provides independent redundancy.

A failure domain is a set of components exposed to a shared fault. Three containers on one host cannot survive the loss of that host. Separate hosts, availability zones and regions can address progressively broader physical faults, but may still share software defects or administrative credentials.

A self-managed load balancing layer can use an active/passive pair with virtual IP failover. Managed cloud services may distribute the load balancing infrastructure across zones. These are illustrative options, not requirements for every application.

## Capacity and overload protection

Suppose an API can safely process 1,000 concurrent requests. If 1,250 arrive simultaneously, it may reject 250 with HTTP 503 rather than accept unbounded work. This is load shedding: it trades some request failures for protection against broader service collapse.

Related mechanisms include bounded queues, rate limits (often HTTP 429), backpressure and additional capacity. Concurrent requests and requests per second are different measurements.

Measure response time, throughput, capacity, saturation and errors before selecting an architectural change. A CDN, cache, session store or additional server should address an identified constraint rather than be added for its own sake.

## Criticality and recovery objectives

Different services deserve different protection according to business impact. A banking transaction database and an internal analytics service need not have identical recovery objectives.

- **RPO (Recovery Point Objective):** acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** target time to restore service.

These are business targets, not guarantees. Redundancy improves availability; independent backups provide recovery from data loss or corruption. Replication may propagate an accidental deletion to every replica.

### Source code protection

Git clones and repository mirrors can provide additional copies of fetched code and history. Geographic replication helps with physical outages; independently controlled, immutable backups can protect against shared credential compromise or destructive changes. Replication lag can mean that the latest commits are not yet present everywhere.

A common backup heuristic is 3-2-1: three copies including the original, two storage media, and one off-site copy. Recovery should also account for repository metadata, deployment artifacts, infrastructure configuration and securely managed secrets. Test restoration rather than assuming backups work.

## Software faults and correlated failures

Identical software running on separate machines may fail for the same reason. A defective release, memory leak, invalid assumption, unhealthy dependency or resource-exhausting process can undermine hardware redundancy.

| Strategy | Purpose |
| --- | --- |
| Automated tests | Discover defects before deployment. |
| Canary releases | Limit initial exposure to a change. |
| Rollback | Restore a previous compatible release. |
| Timeouts and circuit breakers | Limit damage from unhealthy dependencies. |
| Resource limits and isolation | Contain resource exhaustion. |
| Monitoring and telemetry | Detect abnormal behavior and support investigation. |

**Blast radius** describes the scope of impact of a fault. Deploying to five of 100 instances first can limit exposure compared with updating all instances simultaneously, although shared databases and other dependencies may still be affected.

## Cascading failures

A slow dependency can trigger a chain reaction across otherwise healthy components. For example, slow SQL queries hold connections longer, pending API requests accumulate, clients time out and retry, and the additional work further overloads SQL Server.

```mermaid
flowchart TD
    A[Slow database queries] --> B[Connections remain occupied]
    B --> C[API backlog and saturation]
    C --> D[Client timeouts]
    D --> E[Client retries]
    E --> A
```

Retry amplification can turn 1,000 original requests into as many as 4,000 attempts with three retries per request. This is a worst-case count, not necessarily simultaneous load.

## Resilience patterns

The following patterns are practical extensions of the book's discussion of fault containment.

### Circuit breaker, fallback and failover

A circuit breaker monitors failures against a dependency and temporarily stops calls when a configured threshold is crossed.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Cooldown elapsed
    HalfOpen --> Closed: Recovery probes succeed
    HalfOpen --> Open: Recovery probes fail
```

- **Closed:** calls proceed normally and outcomes are monitored.
- **Open:** calls fail fast without contacting the unhealthy dependency.
- **Half-open:** limited calls test whether recovery has occurred.

The threshold might be a failure ratio over a sampling window rather than a fixed consecutive failure count. A breaker protects both the caller and the unhealthy dependency from unnecessary work; it does not repair the dependency itself.

A fallback supplies an alternative response or behavior, whereas failover switches to a replacement instance or service. Neither is inherent to a circuit breaker. If no safe alternative exists, returning HTTP 503 may be appropriate. Cached account product descriptions might be acceptable temporarily; stale balances should not authorize financial transactions.

### Retry, exponential backoff and jitter

Retry transient failures only when another attempt is safe and useful. Exponential backoff increases the delay between attempts; for an initial delay of one second and a multiplier of two, successive waits are 1, 2, 4, 8 and 16 seconds. Cap the delay and attempt count, honor the overall deadline, and add jitter (random variation) to avoid synchronized retry spikes.

Avoid retrying at every layer independently: three attempts at each of three nested layers could generate 27 downstream attempts. Honor server retry guidance where appropriate.

### Idempotency

Pressing an elevator call button ten times should have the same intended effect as pressing it once. Likewise, retrying a transfer after a lost response should not debit the account twice.

A client-generated idempotency key can identify repeated attempts at the same logical operation. The server must scope and persist the key, validate that repeated payloads match, and coordinate deduplication with the business operation so concurrent attempts or crashes cannot produce duplicate effects. A completed duplicate can return the recorded result. Reusing a key for a different transfer should be rejected.

### Bulkhead isolation

Like watertight compartments on a ship, bulkheads isolate resource consumption so one workload cannot exhaust all resources available to another.

For example, an illustrative 100-connection budget could be partitioned into 50 for transactions, 30 for customer operations and 20 for analytics. Analytics cannot use the connections reserved for the other workloads. Separate pools do not isolate shared database CPU, disk or locks; additional measures may be required. Isolation can also leave unused capacity in one compartment while another is saturated.

Bulkheads may apply to worker pools, queues, concurrent operations, memory, CPU and network resources.

### Timeouts and cancellation

A timeout limits how long the caller waits. Cancellation requests that ongoing work stop; it must be propagated and honored by the operation. In .NET, a CancellationToken can carry that signal through application and database calls. A timeout alone does not prove that remote work has stopped or that a transaction was rolled back.

For a five-second end-to-end deadline, an illustrative sequential budget is 500 ms for authentication, 3,000 ms for database work, 1,000 ms for business processing and 500 ms for response overhead and margin. Downstream calls and retries should respect remaining time rather than each receiving a fresh five-second budget.

### Buffering, backpressure and load shedding

A producer generating 1,000 messages per second while a consumer processes 600 creates a backlog of 400 messages per second, or 24,000 after one minute if rates remain constant and no work is rejected.

| Mechanism | Behavior |
| --- | --- |
| Buffering | Temporarily stores excess work; does not solve sustained overload. |
| Backpressure | Signals or blocks a producer so it slows down. |
| Load shedding | Rejects or discards excess work to protect capacity. |

A bounded .NET channel configured with BoundedChannelFullMode.Wait can make asynchronous writers wait when capacity is exhausted. A queue's capacity, retry behavior and overflow policy should match the importance of its messages.

## Human errors

Operators and developers can introduce faults through incorrect configuration, accidental deletion, bad deployments or physical mistakes. The book emphasizes designing for safe operation, separating experimentation from production, testing, recovery, telemetry and training.

Consider an accidental DELETE FROM Customers without a WHERE clause. Practical layers of defense include:

| Layer | Examples |
| --- | --- |
| Prevention | Least privilege, production access controls, input validation and review. |
| Containment | Limited permissions, isolation and explicit transaction safeguards. |
| Detection | Audit trails, telemetry and alerts on unusual activity. |
| Recovery | Tested backups, point-in-time recovery and careful restoration of affected records. |

Database constraints may prevent some destructive operations but are not a general safeguard against deletion. A code rollback does not automatically reverse data changes.

Development and staging environments should be isolated from production and use appropriately protected test data. Gradual deployments, rollback plans, and clear operational procedures limit the impact of mistakes. Branch protection is a small example: requiring pull requests and blocking force pushes reduces opportunities for destructive changes.

Defense in depth combines independent safeguards rather than expecting humans or any single control to be perfect.

## Takeaway

Build reliable systems from components that can fail. Choose protections based on specific risks, measurable requirements and trade-offs. More redundancy is not automatically better when its cost, complexity or shared failure modes undermine the intended benefit.

## References

- Martin Kleppmann, *Designing Data-Intensive Applications* (2017), Chapter 1, Reliability, pp. 6–10.
- ComeShare, *Designing Data-Intensive Applications Reading Notes V2*, Chapter 1, p. 1 (supplementary reading guide).

The original book and third-party notes are not redistributed here.
