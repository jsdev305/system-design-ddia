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

## Human errors and cascading failures

To explore next: cascading failures, operator mistakes, safe environments, gradual rollouts, recovery procedures and monitoring.

## Takeaway

Build reliable systems from components that can fail. Choose protections based on specific risks, measurable requirements and trade-offs. More redundancy is not automatically better when its cost, complexity or shared failure modes undermine the intended benefit.

## References

- Martin Kleppmann, *Designing Data-Intensive Applications* (2017), Chapter 1, Reliability, pp. 6–10.
- ComeShare, *Designing Data-Intensive Applications Reading Notes V2*, Chapter 1, p. 1 (supplementary reading guide).

The original book and third-party notes are not redistributed here.
