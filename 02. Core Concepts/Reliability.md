## 1. The problem
- A system can stay up and still produce wrong answers. Ex: a payment system that's always available but occasionally charges customers twice, or a messaging app that delivers messages out of order
- Available, but not reliable. Users lose confidence faster in a system that gives wrong answers than in one that occasionally goes down
#### Availability asks "Is the system up?". Reliability asks "Is the system doing what it should?"

## 2. What is reliability
- The probability that a system performs its intended function correctly over a given period of time, under specified conditions
	- "Correctly": the right output, not just any output
	- "Over a given period": measured over time, not at a single instant
	- "Under specified conditions": we define what normal operation looks like
- An available system responds. A reliable system responds correctly. We want both, but they're distinct

### Reliability vs related concepts
| Concept | Question it answers | Example |
| :--- | :--- | :--- |
| **Availability** | Is the system responding? | System returns HTTP 200 |
| **Reliability** | Is the response correct? | The balance returned is accurate |
| **Fault tolerance** | Does it keep working when components fail? | Works with one database replica down |
| **Durability** | Is data preserved despite failures? | Data survives disk failure |

- Payment system charging twice: available, unreliable
- Database losing writes during failover: fault-tolerant, not durable
- These are related but independent. Optimizing one can accidentally sacrifice another
	- Ex: aggressive caching for availability can serve stale (incorrect) responses -> trades reliability for uptime

## 3. Measuring reliability
### 1. MTBF (Mean Time Between Failures)
- Average time between failures. Higher = fewer failures
- `MTBF = Total operating time / Number of failures`
- Ex: 10,000 hours, 5 failures -> 2,000 hours (about one failure every 83 days)
- Helps planning: 100 servers with MTBF 2,000 h each -> about one server failure per day across the fleet

### 2. MTTR (Mean Time To Recovery)
- How long it takes to restore the system after a failure. Lower = faster recovery
- `MTTR = Total downtime / Number of failures`
- Ex: 5 failures, 10 hours total repair -> 2 hours per failure
- Includes detection, diagnosis, repair, and verification time
#### Reducing MTTR often has more impact than reducing the failure rate. Can't prevent failures -> recover quickly

### 3. Error rate
- `Error rate = Failed requests / Total requests x 100%`

| System type | Target error rate | Meaning |
| :--- | :--- | :--- |
| **Critical** | < 0.01% | 1 in 10,000 requests fails |
| **Standard** | < 0.1% | 1 in 1,000 requests fails |
| **Tolerant** | < 1% | 1 in 100 requests fails |

### 4. Data correctness
- `Correctness = Correct responses / Total responses x 100%`
- The often-overlooked metric. 99.99% availability and 0.01% error rate, but 1% of successful responses have wrong data -> still a reliability problem
	- Users got a response, just not the right one

## 4. Why systems become unreliable
- **Hardware failures:** disks develop bad sectors, memory corrupts, CPUs overheat, network cards malfunction
	- Predictable statistical patterns, but at scale a daily occurrence, not a rare event
- **Software bugs:** a large share of reliability problems
	- Hardware failures tend to be random and independent. Bugs are systematic: every request hitting the buggy path fails the same way
	- Most dangerous: bugs that don't crash the system but silently produce wrong results
- **Configuration errors:** common and often catastrophic. A typo can take down a service
	- Ex: AWS S3 outage in 2017, a command meant to remove a few servers removed a much larger set
- **Human error:** a leading cause of outages. Mistyped commands, untested deployments, misdiagnosis under time pressure
- **Overload and cascading failures:** fine under normal load, catastrophic when overloaded
	- One component slows -> requests queue -> timeouts fire -> retries multiply the load -> cascades

## 5. Key principles of reliable systems
- **Redundancy:** backup components ready to take over (multiple servers, duplicate network paths, backup databases)
- **Failover mechanisms:** automatically switch to a redundant or standby component when a failure is detected -> continuous operation without noticeable disruption
- **Load balancing:** distribute traffic across multiple servers. Improves performance and stops any single server from being a single point of failure
- **Monitoring and alerting:** track system health and performance, notify engineers before issues become major problems
- **Graceful degradation:** when parts fail, still provide core functionality instead of going offline

## 6. Techniques to enhance reliability
### 1. Redundant architectures
- Have more components than needed. Ex: several web servers behind a load balancer
- One fails -> the load balancer routes traffic to the remaining servers

### 2. Data replication
- Don't store data in a single location. Replicate across multiple databases or data centers
- One database fails -> the system can still access a copy from another location

### 3. Graceful degradation
- Reduced service instead of complete failure. Ex: e-commerce site

| Level | What works |
| :--- | :--- |
| **Full service** | Personalized recommendations, real-time inventory, all payment options |
| **Partial service** | Generic recommendations, cached inventory, primary payment options |
| **Core only** | Browse products, checkout with basic payment |
| **Emergency mode** | Cached product pages, accept orders for later processing |

### 4. Circuit breakers
- In microservices, one failing service can cascade. Circuit breakers detect a failing service and temporarily cut off requests so the system can recover
	- **Closed:** requests pass normally, failures are counted. Failures exceed a threshold (ex: 5 in 30 s) -> circuit opens
	- **Open:** requests fail immediately without calling the dependency. Saves resources, gives the dependency time to recover
	- **Half-open:** after a timeout (ex: 30 s), a limited number of test requests go through. Succeed -> closes. Fail -> opens again

### 5. Idempotency
- Network failures make it unclear whether a request succeeded. Retrying might execute the operation twice
- Idempotent operation: same result no matter how many times it's executed
- Idempotency key lets the server detect retries
	Client -> Server: Transfer $100 (ID: abc123)
	Server -> Database: Insert transfer abc123
	Server -> Client: Response lost
	Client -> Server: Transfer $100 (ID: abc123) [retry]
	Server -> Client: Success (already processed), only $100 transferred, not $200
- First execution stores the key. Later executions with the same key return the stored result without re-executing
- Stripe, PayPal, and other payment processors require idempotency keys for money-moving operations

## 7. Summary
1. Reliability, availability, fault tolerance, and durability are distinct properties. A system can be available and unreliable, or fault-tolerant but not durable
2. MTBF = how often things break. MTTR = how fast we recover
3. Error rate and correctness are both required. No errors but wrong data still fails the user
4. Failures come from many sources (hardware wear, software bugs, configuration mistakes, human error, overload cascades), each needing different defenses
5. Redundancy plus failover keeps the system serving when components die. An untested failover path is a false sense of safety
6. Graceful degradation reduces blast radius. Core flows keep working when optional services fail
7. Circuit breakers stop one slow dependency from taking down the rest. Fail fast, then recover deliberately
8. Idempotency makes retries safe. Money-moving operations should require an idempotency key
#### For any feature: if a dependency returns wrong data, returns slow, or fails entirely, what does the user see, and does the system recover on its own?
