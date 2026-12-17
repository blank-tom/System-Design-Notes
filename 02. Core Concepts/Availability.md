## 1. The problem
- Ex: an online store on one app server + one database (browse, add to cart, place orders)
- The app server crashes -> database is fine, but customers can't use the store
- Handling more load and staying online during failures are related but different problems
#### Availability: making sure the service is there when users need it

## 2. What availability means
- Measures how often users can access and use a system
- A store that processes 10,000 orders/min but goes offline for an hour after one server crash solved scalability, not availability
- Related to reliability, but not the same: a store that accepts orders but calculates the wrong total is available, not reliable

| Property | Question it answers | Store example |
| :--- | :--- | :--- |
| **Scalability** | Can the system handle more load? | Handling 10x more orders during a sale |
| **Availability** | Can users reach and use the system? | Customers can still check out when a server crashes |
| **Reliability** | Does the system behave correctly over time? | Every order total is calculated correctly |

## 3. Measuring availability
- `Availability = Uptime / (Uptime + Downtime)`
- Ex: up 364 days, down 1 day -> 364 / 365 = 99.73%
- One number isn't the full story: define what part of the system and what period
	- Users can still browse while checkout is completely down, and a single store-wide number hides that

| Operation | Availability this month | What users experienced |
| :--- | :--- | :--- |
| **Browse products** | 99.99% | A few minutes of errors |
| **Add to cart** | 99.95% | About 20 minutes of errors |
| **Checkout** | 99.5% | Over 3 hours of failed orders |
| **Whole store (averaged)** | 99.8% | Hides the checkout outage |

#### Measure per operation over a stated window. Checkout matters most to the business and has the worst number

## 4. The nines of availability
| Availability | Downtime per year | Downtime per month | Downtime per week |
| :--- | :--- | :--- | :--- |
| **99% (two nines)** | 3.65 days | 7.3 hours | 1.68 hours |
| **99.9% (three nines)** | 8.76 hours | 43.8 minutes | 10.1 minutes |
| **99.99% (four nines)** | 52.6 minutes | 4.38 minutes | 1.01 minutes |
| **99.999% (five nines)** | 5.26 minutes | 26.3 seconds | 6.05 seconds |
| **99.9999% (six nines)** | 31.5 seconds | 2.63 seconds | 0.6 seconds |

- Each extra nine cuts allowed downtime by ~10x -> much less time to detect and recover
	- At four nines, one incident taking an hour to fix uses up the whole year's budget
- Higher targets cost more: redundancy, spare capacity, automation, monitoring, testing, faster recovery

| Target | Typical requirements |
| :--- | :--- |
| **99.9%** | A second server, basic monitoring, a person who can respond within a few hours |
| **99.99%** | Automatic failover, health checks, on-call rotation, tested recovery procedures |
| **99.999%** | Redundancy at every layer, multiple locations, automated recovery with no human in the loop |

## 5. Components in series
- Request path: web server -> app server -> database. All three must be available -> series dependency
- Independent failures, each 99.9%: `0.999 x 0.999 x 0.999` = ~99.7%
- Compounds with every component: 5 components at 99.9% -> ~99.5% (~44 hours down/year vs under 9 hours for one)
#### Every required component adds a point of failure. Even if each part is highly available, the whole system can be lower

## 6. Components in parallel
- Two app servers, either can handle the request -> parallel
- Each 99.9% (down 0.1%). Both down at once (independent): 0.1% x 0.1% = 0.0001%
- Availability = 100% - 0.0001% = 99.9999% (six nines, in theory)
- Assumptions:
	- Traffic can reach the healthy server, and it has capacity for the extra load
	- Applies only to these two servers, not the database or the rest of the path
- Series vs parallel are mirror images
	- Series: fails when any one component fails -> lower than the weakest part
	- Parallel: fails only when every redundant component fails together -> higher than any single part

## 7. Why independence matters
- Two servers can fail together: same power source, same faulty deployment, shared network dependency

| Failure category | Examples | Hits both servers when |
| :--- | :--- | :--- |
| **Hardware** | Drive, server, switch, or power supply stops working | They share a rack, power feed, or switch |
| **Software** | Bug, memory leak, deadlock, cascading failure | They run the same faulty release |
| **Network** | Packet loss, latency spikes, partition, DNS failing | Same network path or DNS entry |
| **Human error** | Wrong config value, bad deployment, accidental deletion | Same change applied to both |

- Hardware: rare at small scale, routine at large scale. Thousands of servers see drives and power supplies fail every week -> assume any machine can disappear at any time
- Redundancy: another way to handle requests, designed to survive the complete failure of one server or node
#### Adding more machines isn't enough

## 8. Active-passive redundancy
- One component handles traffic, another stays ready as a standby
- Ex: primary database accepts writes and replicates to the standby
- Primary fails -> monitor detects it -> standby promoted to primary -> app connections redirected. This is failover
- Single active writer = easy to coordinate, no question which copy has the latest order
- Trade-off: failover takes time (detect, promote, reconnect) -> brief interruption
### Pros
- One clear writer: easy to coordinate
- Simple to reason about: one active copy, one backup
- Lower resource use: standby doesn't serve production traffic
### Cons
- Failover takes time
- Standby may be untested: a backup that never serves real traffic can surprise us in an outage
- Split-brain risk: monitor promotes the standby while the old primary is alive -> both may accept writes
### Standby readiness
| Standby type | State | Failover time | Cost |
| :--- | :--- | :--- | :--- |
| **Cold** | Not running, may need data restored | Minutes | Lowest |
| **Warm** | Running and configured, not serving traffic | Seconds to minutes | Medium |
| **Hot** | Running, data in sync, ready to serve | Seconds | Highest |

- Cold: must start it first, may restore latest data
- Warm: running, but needs to catch up on recent changes and be promoted
- Hot: stays up to date, takes over almost immediately
- More prepared standby = more infrastructure to keep running
#### Test the standby under realistic production load. A backup that can't handle the traffic is useless

## 9. Active-active redundancy
- Ex: app servers. Both handle requests through a load balancer. One fails -> the other is already running
- Survivor needs spare capacity: if both are near their limits, losing one can overload the other
- Either server must handle any request -> shared state (cart, session) lives outside the app servers in a shared data store
	- Why stateless app servers work well with active-active
### Pros
- No failover delay
- Every node tested under real load: no untested backup
- Better use of hardware: no machine sits idle
### Cons
- Needs spare capacity: each server must absorb the others' share
- Needs shared state outside the servers
- Harder for databases: multiple active writers must coordinate changes
### Health checks and the load balancer
- Health checks decide which servers get traffic. Unhealthy server -> no new requests
- Detection isn't instant: checks run every few seconds, server marked unhealthy after several failures in a row. Requests in progress or sent in that window may still fail
- A good health check verifies the server can actually handle requests, not just that the process is running
- The load balancer itself needs redundancy, otherwise it's a single point of failure
	- Managed cloud load balancers (AWS, Google Cloud, Azure) run redundantly already
	- Self-managed data center: two load balancer instances sharing a virtual IP, the standby takes over the address when the active one fails

## 10. Spreading across locations
- Redundant components in the same building still go down together in a facility-wide power or network outage

| Level | What it is | Protects against | Latency between copies |
| :--- | :--- | :--- | :--- |
| **Availability zones** | Separate data centers in the same region, fast links | One data center losing power or network | Low, a few ms |
| **Regions** | Separate geographic areas (US East, Europe) | Regional disasters and region-wide outages | Higher, tens of ms or more |
| **Multiple cloud providers** | Different providers (AWS, Google Cloud) | A provider-wide outage | Variable |

- Wider separation = new trade-offs: replicating to a distant region adds latency

| Replication | How it works | Data loss on failover | Effect on writes |
| :--- | :--- | :--- | :--- |
| **Synchronous** | Write succeeds only after the remote replica confirms | None | Every write waits for the round trip to the other region |
| **Asynchronous** | Write confirmed immediately, replica catches up later | Possible, last few seconds or minutes | No added latency |

- Multiple providers: more isolation, but more operational complexity (different tooling, networking, failure behavior)
- Default for most apps: two or more availability zones. Multi-region when a regional outage is unacceptable or users are spread globally
#### Redundancy isn't free: every standby, replica, and extra location costs money and adds something to operate

## 11. Handling overload with queues
- Failures can come from overload, not only broken components
- Ex: big sale spike, confirmation emails slow checkout (each request waits on the email provider)
- Save the order first, put an email job in a durable queue. Background workers process them separately -> customers don't wait for the email
- Worker fails -> another worker retries. The queue holds the job until a worker confirms it's done, so a crash mid-send doesn't lose the email

## 12. Containing cascading failures
- Ex: product recommendation service gets slow -> app requests wait on it -> app servers run out of threads and connections -> slowdown spreads, including to checkout. This is a cascading failure
- Timeouts: requests don't wait forever
- Circuit breaker: temporarily stop calling a dependency that keeps failing
	- Closed: calls succeed, requests pass through
	- Open: failures pass a threshold -> rejects calls immediately without waiting
	- After a cooldown: lets a few test requests through to check recovery

| Protection | What it does | Store example |
| :--- | :--- | :--- |
| **Timeout** | Gives up on a call after a fixed wait | Stop waiting for recommendations after 200 ms |
| **Circuit breaker** | Stops calling a failing dependency, then probes for recovery | Skip the recommendation call while it's down |
| **Fallback** | Returns a reduced but usable response | Product page without recommendations |

- Recommendations are still down, but the failure is contained. Checkout never needed them and keeps working at full speed

## 13. Summary
#### Design for components to fail while keeping a usable path available for customers

| Technique | Failure it handles | Applied in the store |
| :--- | :--- | :--- |
| **Measure per operation** | A single number hiding a real outage | Track checkout availability separately from browsing |
| **Active-passive with failover** | Primary database going down | Standby promoted to primary |
| **Active-active behind a load balancer** | An app server going down | The other server keeps serving |
| **Health checks** | Traffic sent to a broken server | Unhealthy servers removed from rotation |
| **Multiple zones or regions** | A whole facility or region going down | Store runs in more than one location |
| **Durable queues** | Overload from slow background work | Confirmation emails sent by workers |
| **Timeouts, circuit breakers, fallbacks** | A slow dependency dragging everything down | Product pages without recommendations |
