## Group 1: Networking foundations
## 1. Client-Server model
- the client ask the server for something, so the server responds.
- the request: store, retrieve, or modify data
- the server receive and process the request

#### But the server needs an address to find the client in order to locate and communicate

## 2. IP address
- IP address identify machines on a network
- Each servers, load balancers, or database nodes has an IP address that others use to reach it

## 3. DNS ( Domain name system)
- maps easy to remember domain name to their corresponding IP address
- Type the Domain name into the browser -> it ask a DNS server for their corresponding IP address -> Uses the IP to establish a connection with the server and makes the request
- Resolution: browser cache -> DNS resolver (usually from the ISP) -> root servers -> TLD servers (.com, .org) -> authoritative name server of that domain
- The result is cached at every level, so the chain isn't repeated on every request
- Also used for load balancing (return different IPs for the same domain) and failover (point traffic to a backup server when the primary is down)

## 4. Proxy vs Reverse proxy
- Proxy: a middleman between clients and servers

| | Forward proxy | Reverse proxy |
| :--- | :--- | :--- |
| **Sits in front of** | Clients | Servers |
| **Hides** | The client's identity (server sees the proxy's IP) | The server's identity (client thinks it talks to one server) |
| **Examples** | VPN, corporate proxy | Nginx, HAProxy |
| **Use cases** | Privacy, content filtering, bypassing geo-restrictions | SSL termination, caching, compression, load balancing |

## 5. Latency
- The time it takes for data to travel from point A to point B, measured in ms
- Directly impacts user experience: ~100 ms barely noticeable, 1 s feels sluggish, 3 s users start leaving
- Where it comes from:
	- Network distance (speed of light in fiber)
	- Serialization (converting data to bytes)
	- Processing time on the server
	- Queuing delays when the server is busy
- Can't beat physics: Mumbai -> New York is always slower than Mumbai -> a nearby server
- Fixes: CDNs (content from nearby edge nodes), caching (skip round trips to the database), regional deployments (servers closer to users)
#### Reducing latency is one of the most common non-functional requirements

## 6. HTTP / HTTPS
- HTTP: the language clients and servers use on the web; defines how requests are structured and how responses come back
- HTTPS: HTTP encrypted with TLS so nobody can eavesdrop (the TLS handshake adds an extra round trip)
- HTTP is stateless: each request is independent, the server doesn't remember previous ones
	- Easier to scale: any server can handle any request
	- But we need cookies, tokens, or sessions to maintain state across requests
### Remember:
- Methods: GET, POST, PUT, DELETE
- Status codes: 200 OK, 404 Not Found, 500 Server Error
- Headers: authentication, caching, content type

## Group 2: APIs and communication
## 7. API (Application Programming Interface)
- A contract between two pieces of software: what you can ask for, how to ask, and what you get back
- Analogy: a restaurant menu. Menu = API docs, order = request, food = response, kitchen = server (hides the complexity)
- Most modern APIs use JSON over HTTP: client sends a request to an endpoint (URL), server processes it and returns a status code + data
- Different styles exist for different needs: REST and GraphQL

## 8. REST API
- REST (Representational State Transfer): the most common API style. Everything is a resource, interacted with through standard HTTP methods
- Maps to CRUD, each resource has its own URL

| Operation | HTTP method | Example |
| :--- | :--- | :--- |
| **Create** | `POST` | `POST /users` |
| **Read** | `GET` | `GET /users/123` |
| **Update** | `PUT` / `PATCH` | `PUT /users/123` |
| **Delete** | `DELETE` | `DELETE /users/123` |

- Key principles: stateless (no session on the server), cacheable, uniform interface (consistent URL patterns)
- Drawback: data from multiple resources means multiple requests

## 9. GraphQL
- Developed by Facebook: the client sends one query describing the shape of the data it wants, the server returns exactly that
- Ex: a user's profile with their posts
	- REST: 2 requests (`/users/123` and `/users/123/posts`)
	- GraphQL: 1 query
- Trade-offs:
	- More complexity on the server (a resolver for each field)
	- Harder caching (every query is different)
	- Performance issues if clients request deeply nested data
#### REST is the safer default. GraphQL fits systems where clients need flexible data fetching (e.g. social media feeds)

## 10. WebSockets
- HTTP is one-way: the client always initiates. Chat apps, live scores, collaborative editors need the server to push updates
- Starts as a regular HTTP request, then upgrades (`101 Switching Protocols`) to a persistent, bidirectional connection
- Both sides can send messages at any time without the overhead of new HTTP connections
- Downside: stateful. The server tracks every open connection -> harder to scale, and if a server goes down its connections are lost

## 11. Webhooks
- Flip the model: instead of the client polling ("has anything changed?"), the server sends a notification when an event happens
- The client registers a callback URL, the server POSTs to it whenever the event occurs
- Ex: Stripe payment notifications, GitHub push triggering a CI/CD system (Jenkins), Twilio message delivery status
- Challenge: reliability. What if our server is down when the webhook fires? -> retry logic, event logging, idempotency handling
#### Use for async event notifications between services, especially with third-party platforms

## Group 3: Data storage
## 12. Databases
- An organized collection of data that supports efficient storage, retrieval, and manipulation. No single "best" database

| Type | Examples | Good for |
| :--- | :--- | :--- |
| **Relational** | PostgreSQL, MySQL | Structured tables with relationships; transactional data where consistency matters |
| **Document** | MongoDB | Flexible JSON-like documents; varied or evolving schemas |
| **Key-value** | Redis, DynamoDB | Like a hash map; very fast lookups by key |
| **Graph** | Neo4j | Relationships as first-class citizens; social networks, recommendation engines |

#### Choose based on the data model, query patterns, and scalability requirements. No right answer without context

## 13. SQL vs NoSQL
- SQL: strict schema, supports ACID transactions
- NoSQL: trades some of that rigidity for flexibility and horizontal scalability

| | Choose SQL when | Choose NoSQL when |
| :--- | :--- | :--- |
| **Consistency** | Strong consistency needed (banking, inventory), ACID guarantees | Can relax it |
| **Queries / schema** | Complex queries with joins, well-defined schema that rarely changes | Schema evolves frequently, data is naturally unstructured (logs, social posts) |
| **Scale** | Moderate | Horizontal scalability, high write throughput |

- Most production systems use both. Ex: e-commerce
	- Orders in PostgreSQL (needs ACID)
	- Product catalog in MongoDB (flexible schema, read-heavy)
#### Explain why we choose one over the other for a specific part of the system

## 14. Database indexing
- Without an index, finding a row means scanning every row. Fine for 100 rows, a disaster for 100 million
- Index: a data structure that makes lookups fast, like the index at the back of a textbook
- Most databases use B-tree by default: a sorted, balanced tree, O(log n) lookups
	- Ex: an index on `email` builds a separate B-tree mapping email values to row locations on disk
- Trade-off: faster reads, slower writes (every INSERT or UPDATE also updates the index) and extra storage
- Index columns used in `WHERE` and `JOIN`, but don't index everything

## 15. Vertical partitioning
- Splits a wide table (dozens of columns) into narrower tables, each holding a subset of columns, joined by a shared key
- Separate data by access pattern. Ex: a profile page needs name and avatar, not the billing address
	- Each query reads only the columns it needs -> fewer bytes from disk, faster responses
- Also: better security (billing data gets stricter access controls) and each partition can be optimized independently (different indexes, storage engines)
#### Use when a table has many columns accessed in different contexts

## 16. Caching
- Stores frequently accessed data in a fast layer (usually memory) so we don't hit the database on every request. The most effective technique for read performance
- Cache-aside (lazy loading):
	Application -> Cache: Check for data
	Cache -> Application (Hit): Return immediately
	Application -> Database (Miss): Read data
	Application -> Cache: Store the result
	Application -> Client: Return data
- Popular in-memory caches: Redis, Memcached
- The hard part is invalidation: when the data changes, the cache must be updated or cleared
	- TTL (time-to-live): data expires automatically
	- Write-through: update cache and database together
	- Write-behind: update cache first, database later

## 17. Denormalization
- Normalized: data split across many tables to avoid duplication. Clean, but joining 5 tables to load one page is slow
- Denormalization: deliberately add redundant data to reduce the number of joins
- Ex: orders table also stores `user_name` and `product_title` -> one read returns everything
	- Trade-off: if a user changes their name, it must be updated in multiple places
- A read optimization: use for read-heavy systems with expensive joins. Very common in NoSQL (no native joins)
#### Always pair it with a strategy to keep the redundant data consistent

## 18. Blob storage
- Blob = binary large object: images, videos, PDFs, backups. Doesn't fit rows and columns
- Blob storage (ex: Amazon S3): stores massive amounts of unstructured data cheaply and reliably
- Pattern: store the file in blob storage -> get back a URL -> store the URL in the database
	- The database stays lean (a URL string, not a 10 MB image)
- Optimized for large, immutable files: high durability (S3: 99.999999999%, "11 nines"), cheap, built-in CDN integration
#### Media (images, videos, documents) -> blob storage, referenced by URL in the database

## Group 4: Scaling
## 19. Vertical scaling (scale up)
- Get a bigger machine: more CPU, more RAM, faster disks. No code changes required
- Pros: simple, no need to distribute work across machines. One powerful server handles a surprising amount of traffic (startups, small-to-medium apps)
- Cons:
	- Hard ceiling: the largest instances have limits and get disproportionately expensive
	- Single point of failure: that one big server goes down, everything goes down

## 20. Horizontal scaling (scale out)
- Add more servers and distribute the load. No theoretical upper limit
- How every large-scale system works (Google, Netflix, Amazon: thousands of servers behind load balancers)
- The catch: the application must be designed for it
	- Servers should be stateless: any server can handle any request without local state
	- Session data lives in a shared store (ex: Redis), not in server memory
	- Needs a load balancer, and the database needs its own scaling strategy (replication, sharding)
#### More complexity, but it removes the ceiling

## 21. Load balancers
- Sit between clients and the server pool, distribute incoming requests so no single server is overwhelmed

| Algorithm | How it works |
| :--- | :--- |
| **Round Robin** | Requests go to servers in order |
| **Least Connections** | Send to the server handling the fewest requests |
| **Weighted** | Servers with more capacity get more traffic |

- Health checks: if a server stops responding, traffic is routed to healthy servers
- Two benefits: scalability (load spread across many servers) and availability (route around failures)
- Always placed in front of application servers. Some systems use multiple layers (web servers, application servers, databases)

## 22. Replication
- Copies data across multiple database servers
- Common setup, primary-replica: all writes go to the primary, changes are replicated to replicas that serve reads
- Most apps are read-heavy -> reads go to replicas -> offloads the primary
	- Replica fails: reads are redirected to other replicas
	- Primary fails: a replica can be promoted
- Trade-off: replication lag. A small delay before writes on the primary show up on replicas -> reads may be slightly stale
	- Fine for most cases (a tweet appearing half a second later)
	- Critical operations (ex: account balance) should read from the primary

## 23. Sharding
- Splits data across multiple database nodes, each holding a different subset. Replication: every node has all the data. Sharding: each node has a portion
- Distributes both storage and write load -> handles write scaling when a single primary can't keep up
- The shard key decides which shard holds each piece of data
	- Hash-based: hash the key (ex: `user_id`), use modulo to pick a shard
	- Range-based: consecutive key ranges go to each shard
	- A bad key creates hot shards: one node gets most of the traffic
- Challenges: cross-shard queries (joins across shards are expensive), rebalancing (a new shard means redistributing data), operational complexity

## Group 5: Distributed systems
## 24. CAP theorem
- A distributed system can only guarantee 2 of 3:
	- Consistency: every read returns the latest write
	- Availability: every request gets a response
	- Partition tolerance: the system works even if network links between nodes fail
- Partitions are unavoidable in distributed systems -> the real choice is CP vs AP

| | CP | AP |
| :--- | :--- | :--- |
| **Behavior** | Refuses to serve requests if it can't guarantee the data is up to date | Always responds, even if the data may be slightly stale |
| **Examples** | MongoDB, HBase | Cassandra, DynamoDB |
| **Better for** | Banking, inventory (stale data causes real problems) | Social media feeds, product catalogs, analytics |

## 25. CDN (Content Delivery Network)
- A network of servers distributed globally that cache and serve content from locations close to users
- Instead of every request traveling to the origin server (ex: in Virginia), users get content from the nearest edge node
- Mainly static content: images, CSS, JavaScript, videos. Some (ex: Cloudflare) also cache dynamic content or run serverless functions at the edge
- First user in a region: cache miss (goes to origin). Later users: cached copy, much faster
- Providers: CloudFront (AWS), Cloudflare, Akamai
- Benefits: lower latency, less load on the origin, better availability (cached content can still be served if the origin is down)
#### Include a CDN whenever the system serves media or static assets

## 26. Idempotency
- Requests can fail and be retried. A timeout doesn't mean the request failed: the server may have processed it and the response got lost -> retry could charge a customer twice or send duplicate emails
- Idempotent operation: the same result no matter how many times it's executed
	- `GET` and `DELETE` are naturally idempotent
	- `POST` is not
- Idempotency key: a unique ID the client sends with each request
	Client -> Server: POST /payments (Idempotency-Key: abc-123)
	Server -> Server: Process payment, store key abc-123
	Client -> Server: Retry after a network issue (same key)
	Server -> Client: Key already seen, return the stored result (no duplicate charge)
- Stripe, PayPal, and most payment APIs require idempotency keys
#### Mention it for payments, order creation, or any operation where duplicates would be harmful

## Group 6: Architecture patterns
## 27. Microservices
- A monolith (single codebase) gets hard to maintain, deploy, and scale. Microservices split the app into small, independent services, each with one business capability and its own database
- Each service can be developed, deployed, and scaled independently
	- Payments service under heavy traffic: scale just that service
	- Bug in inventory: fix and deploy without touching anything else
	- Different teams can own different services, even use different languages
- Downsides:
	- Distributed systems complexity (network calls instead of function calls)
	- Data consistency across services (no shared database, no easy joins)
	- Operational overhead (monitoring, deploying, debugging dozens of services)

## 28. Message queues
- Synchronous calls (service A calls B and waits) create tight coupling: B is slow or down, A suffers too
- A message queue is an intermediary that stores messages until the consumer is ready
- Ex: a user places an order. The Order Service drops a message on the queue and moves on, without waiting for the email, inventory update, and analytics
	- Each downstream service picks it up at its own pace
	- Email service down for a minute: messages wait and get processed when it's back

| Benefit | Meaning |
| :--- | :--- |
| **Decoupling** | Services don't need to know about each other |
| **Buffering** | Absorbs bursts during traffic spikes |
| **Reliability** | Messages persist even if consumers crash |
| **Scalability** | Add more consumers to process faster |

- Popular choices: Kafka (high throughput, event streaming), RabbitMQ (traditional message broker), SQS (managed AWS service)

## 29. Rate limiting
- Controls how many requests a client can make within a time window
- Prevents abuse, protects backend services, ensures fair usage

| Algorithm | How it works |
| :--- | :--- |
| **Token Bucket** | Tokens refill at a fixed rate, each request costs a token |
| **Sliding Window** | Count requests in a rolling time window |
| **Fixed Window** | Count requests in discrete time intervals |

- Typically sits at the API gateway level and uses a fast store like Redis to track request counts per client
- Used for: preventing DDoS, protecting expensive operations (ex: database queries), enforcing API usage tiers (ex: free 100 req/min, paid 10,000), stopping one bad client from ruining it for everyone

## 30. API gateway
- A single entry point for all client requests. Clients talk to the gateway instead of directly to dozens of microservices
- Handles routing, authentication, rate limiting, and other cross-cutting concerns in one place (otherwise every service would implement them separately)
- Simplifies the client: knows one URL, the gateway routes each request to the right service based on the path
- Extra capabilities:
	- Request/response transformation (convert between protocols or data formats)
	- Response aggregation (combine results from multiple services into one response)
	- Caching
	- Circuit breaking (stop requests to a failing service)
- Popular options: Kong, AWS API Gateway, Nginx
