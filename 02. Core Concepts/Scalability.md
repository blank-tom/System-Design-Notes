## 1. The problem
- Ex: a social media app (profiles, posts, feeds) running on one server with the database on it
- More users -> more requests and more data -> the server can't finish work fast enough
	- Requests wait, pages load slowly, some time out
- Need to handle the extra load while staying responsive
#### Scalability: a system's ability to handle more load by adding resources

## 2. What scalability means
- Ex: handle 5,000 requests/s instead of 1,000 while still meeting response-time requirements
	- Give the server more memory, or add servers to share the work
- Doubling resources doesn't always double capacity. A second app server doesn't help if every request waits on the same slow database
- Scalability is not yes/no: a system can scale well for one kind of growth and poorly for another
#### Be specific about what is growing: requests, active users, or stored data

## 3. Measuring the load
| Metric | What it measures | Example |
| :--- | :--- | :--- |
| **Requests per second** | How often requests arrive | 1,000 requests/s |
| **Concurrent users** | Users active at the same time | 20,000 users online now |
| **Data volume** | Amount of data stored | 2 TB of profiles, posts, images |

- 1M registered users != 1M users at once. Most are idle
- Request type matters: 1,000 profile reads/s is very different from 1,000 video uploads/s

| Request | Work involved | Relative cost |
| :--- | :--- | :--- |
| **Read a profile** | One indexed lookup, small response | Low |
| **Load a feed** | Many lookups, sorting, assembling a page | Medium |
| **Upload a video** | Transcoding, large file storage, heavy CPU | High |

#### User count alone isn't enough: need how often requests arrive and what each one asks of the system

## 4. Finding the bottleneck
- Ex: requests normally take 50 ms, now 500 ms and some fail -> check CPU, memory, disk, database queries

| What we check | Symptom | Likely cause |
| :--- | :--- | :--- |
| **CPU usage** | Sitting at 100% | More computation than the cores can handle |
| **Memory** | Swapping or out-of-memory errors | Working data no longer fits in RAM |
| **Disk activity** | High I/O wait | Database reading from slow storage |
| **Database queries** | A few queries take most of the time | Missing index or inefficient query |

- Bottleneck: the component that limits how much work the system can handle
- Remove one bottleneck -> another usually becomes the next limit. It's a loop, not a one-time step
#### Identify the cause before adding resources: adding app servers won't fix a slow query

## 5. Vertical scaling (scale up)
- Make the existing machine more powerful. Ex: 4 cores / 16 GB -> 8 cores / 32 GB
- Often works with few or no code changes
- The upgrade must match the problem
	- More CPU won't help if requests wait on a slow disk -> faster storage
	- Full memory -> more RAM. Saturated network link -> faster network interface
### Pros
- Simplicity: still one machine to run
- Few or no code changes
- No network between components: no added latency from machines talking to each other
### Cons
- Hardware ceiling: one machine can only get so powerful
- Cost: larger machines get expensive, price grows faster than capacity
- Downtime: an upgrade may need a restart
- Single point of failure: if it's the only server, nothing takes over when it fails

## 6. Separating the database
- App and database compete for the same CPU, memory, disk on one server
- Move the database to its own machine so each can be sized separately
	- Database: more memory (keeps frequently accessed data close, avoids disk reads)
	- App server: more CPU
- Still vertical scaling: two machines, each scaled up on its own

## 7. Horizontal scaling (scale out)
- Run the app on several servers with a load balancer in front, which distributes requests
- Need more capacity -> add a server. Auto-scaling adds/removes servers as demand changes
- Unhealthy server -> load balancer stops sending it requests. Others must have spare capacity to absorb its share
### The session problem
- User logs in via Server 1 (session only in its memory), next request goes to Server 2 -> not recognized as logged in
- Sticky session: load balancer always routes a user to the same server
	- Less freedom to distribute traffic (some servers carry more active users)
	- Server fails -> its session data is lost, those users must log in again
### Stateless application servers
- Move session data to a shared store (ex: Redis). Any app server can look up the same session
- Files (ex: user uploads) go to shared storage like S3, not a server's local disk
- Servers are stateless: the system still has state, it just lives outside the app servers
	- Easy to add, remove, or replace a server: nothing to load, and a failed server takes nothing with it

## 8. Vertical vs Horizontal scaling
| | Vertical scaling | Horizontal scaling |
| :--- | :--- | :--- |
| **How it works** | Make one machine more powerful | Add more machines behind a load balancer |
| **Code changes** | Usually none | Servers must be stateless |
| **Limit** | The largest available machine | Add servers as long as shared components keep up |
| **When a server fails** | Nothing takes over | Load balancer routes around it |
| **Cost curve** | Grows steeply at the high end | Roughly linear per server |
| **Operational complexity** | Low | Higher: more machines, network calls, shared data |

- Can combine them: several app servers + one larger database machine
- Next question: how to keep that database from being overwhelmed by queries from all those app servers

## 9. Caching
- Many queries read the same popular profiles -> keep copies in a cache instead of repeating the query
- Cache-aside:
	App -> Cache: Check for the profile
	Cache -> App (Hit): Return the value
	App -> Database (Miss): Read the profile
	App -> Cache: Store the result for later requests
- Less database work, faster repeated reads (memory beats a database query)
- When a profile changes, the cached copy must be updated, removed, or expire. Otherwise users see the old value
	- Delete the cached entry on change: next read refills it from the database
	- Write to both database and cache: cache stays warm, but two places to keep in sync
	- TTL on each entry: accept stale values until it expires
### Scaling the cache
- One cache server can run out of memory or processing capacity
- Spread entries across several nodes, using the key to decide where an entry belongs
	- More total space, and different nodes handle different requests at the same time

## 10. Read replicas
- Caching helps repeated reads, but uncached data (fresh feed, rarely viewed profile, search over recent posts) still hits the database
- Read replica: a separate database that keeps a copy of the primary's data
- Writes go to the primary, which sends changes to the replicas. Reads are spread across the copies
- Every write still goes through the primary: more read capacity, same write limit
- Replication lag: small delay between a write on the primary and it showing on a replica
	- Ex: user edits a profile, reads it back from a replica that hasn't caught up
	- Most reads tolerate it. Reads that must see the latest write -> read from the primary

## 11. Sharding
- Writes or data size outgrow the primary. Replicas don't help: each stores the full data set and every write still lands on the primary
- Sharding: divide data across separate databases (shards)
	- Ex: user ID decides which database stores a user's profile and posts. That user ID is the shard key
- Each shard handles only its portion. Different shards process writes at the same time -> spreads storage and write traffic
- Adds work for the application
	- Query touching one user (load a profile): one shard
	- Query spanning many users (search all posts): runs on every shard, results merged
#### Pick a shard key that keeps common queries inside one shard

## 12. Queues and background work
- Some work doesn't need to finish before responding. Ex: notifying followers after a post. A user with many followers would wait too long
- Save the post -> put a notification job on a queue -> respond. Background workers process jobs separately
- Short traffic spike: jobs wait in the queue while workers catch up. Backlog keeps growing -> add more workers (if the work can be shared safely)
- The queue doesn't reduce total work. It separates it from the user's request, so response time no longer depends on it

## 13. Verifying the change
- Test with a workload similar to the expected one: compare requests finished, time taken, failures

| Measurement | Before | After | What it tells us |
| :--- | :--- | :--- | :--- |
| **Requests completed per second** | 1,000 | 5,000 | Whether capacity actually grew |
| **Median response time** | 50 ms | 45 ms | What a typical request experiences |
| **99th percentile response time** | 500 ms | 120 ms | What the slowest 1% experience |
| **Failed requests** | 2% | 0.1% | Whether work is dropped under load |

- Look beyond the average: 60 ms average can hide a group of requests taking 2 s. Use percentiles (p95, p99)
- Also check: cost (affordable at expected load) and correctness (a faster system that loses writes or returns the wrong profile hasn't improved)
- No fixed user count for each step. Depends on the work the app does
	- Large data per user -> may need sharding early
	- Little reading and rarely writing -> single database for years

## 14. Summary
#### Find the bottleneck, make a change that addresses it, measure the result

| Step | Change | Bottleneck it addressed |
| :--- | :--- | :--- |
| 1 | Upgrade the machine | CPU or memory on a single server |
| 2 | Separate the database | App and database competing for one machine |
| 3 | Distribute traffic across stateless servers | One app server at its limit |
| 4 | Add caching | Repeated reads of the same data |
| 5 | Add read replicas | Total read volume on the database |
| 6 | Shard the database | Write volume and data size on the primary |
| 7 | Use queues for background work | Slow work inside the user's request |
