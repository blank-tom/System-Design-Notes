## 1. The problem
### Suppose you build a photo-sharing app: Signups, photo uploads, follow others, scrolling through a feed of photos, ...
- 1 server: can handle ~1000 users, storing their data and photos 
- Issues arise when the number of users goes up (eg 10 million users): same code, but
	- Storage: where do we store 100s of terabytes of user photos?
	- Failures: what happen when the server crashes? 
	- Distance: How can we ensure the feed stays fast even if the server is located across the globe?
	- Spikes: what happens when millions of users try to at the same time?

#### These are no longer problems solved by a single functions, it depends on the how the system is designed and how different parts interact


## 2. What System Design means

### System design: the process of deciding what components a system needs, what each one is responsible for, how they communicate, how data flows between them so the system meet its requirement
- Code: functions, classes, data structures, algorithms, ...
- System: server, databases, caches, queues, storage, connecting networks, ...

| | Writing code | Designing a system |
| :--- | :--- | :--- |
| **Building blocks** | Functions, classes, data structures | Servers, databases, caches, queues, storage |
| **Connections** | Function calls, return values | Network requests, messages, replication |
| **Typical question** | Is this algorithm correct and efficient? | Can these components handle the load, and what happens when one fails? |
### Remember:
- What happens when one of these components slow down or fails?
- How the system behave as traffic and data grows?


## 3. Requirements
#### For the photo-sharing app
### Functional requirements: what a system should do
- Upload photos
-  Follow other users
- Like posts 
- View their feed

### Non-functional requirements: how well the system should do those things
- The feed should load in under 200 ms 
- The app should remain available even if a server fails
- Uploaded photos shouldn't be lost

#### Both groups influence the designs in different ways. Functional requirements help decide which features, APIs and components the system needs. Each features usually maps to an API, and each API touches a specific parts of the system

| Feature | API | Components involved |
| :--- | :--- | :--- |
| Upload a photo | `POST /photos` | App server, database, object storage |
| Follow a user | `POST /follows` | App server, database |
| Like a post | `POST /likes` | App server, database |
| View the feed | `GET /feed` | App server, cache, database |

#### Non-functional requirements shape how those components are design, their capacity, how failures are handled, where the system should run. The 200ms feed target might need a cache. Availability means more than 1 server. Durability target how and where the data and photos are stored

##### Different in users amount -> different system designs

## 4. Building blocks

![[mermaid-diagram-2026-12-06-230749.png]]

- Client: Send requests to the system
- DNS: translate a domain name into the address of a server
- Load balancer: distribute incoming request evenly across multiple application servers
- Application servers: run the logic
- Databases: store structured data such as users, follows, and photo metadata
- Object storage: holds large files (photos)
- Caches: keep frequently access data in memory
- CDN (Content Delivery Network): store copies of static content (images) on closer servers to users for faster deliveries
- Message queues: move works that doesn't need to finish immediately to reduce wait time

#### Decide which of theses blocks we need and how they should work together

## 5. Following a request  
##### Uploading a photo
	Client -> Load Balancer: Upload photo request 
	Load Balancer -> Application Server: Route request 
	Application Server -> Database: Save metadata (owner, caption, timestamp) 
	Application Server <-- Client: Return pre-signed URL 
	Client -> Object Storage: Upload image bytes directly 
	Object Storage <-- Client: Upload complete 
	Client -> Message Queue: Enqueue post-upload job 
	Message Queue -> Background Workers: Consume processing job 
	Background Workers -> Background Workers: Generate thumbnails & update follower feeds

##### Reading the feed
	User -> App Server: Opens feed 
	App Server -> Cache: Check if posts are in cache 
	Cache -> App Server (Yes): Return cached posts 
	Cache -> Database (No): Read from database 
	Database -> Cache: Store result in cache 
	Cache -> App Server: Return cached posts 
	App Server -> CDN: Load images from CDN

| Component | Why it's there |
| :--- | :--- |
| CDN | Reduces latency for image downloads |
| Message queue | Keeps slow work out of the request path |
| Cache | Reduces database load for repeated reads |
| Object storage | Gives us a scalable place to store large files |

## 6. What we design for
| Quality             | What it means                                                                                                           | Photo app example                              |
| :------------------ | :---------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------- |
| **Scalability**     | The system's ability to handle more users, traffic, and data as demand grows                                            | Going from a few thousand users -> ten million |
| **Availability**    | Keeping the system accessible when users need it, even when some components fail                                        | The app stays up when one server crashes       |
| **Reliability**     | The system continues to behave correctly without losing, duplicating, or corrupting data                                | An uploaded photo is never lost or saved twice |
| **Performance**     | Latency (how long a request takes) and throughput (how many requests the system can handle over a given period of time) | The feed loads in under 200 ms                 |
| **Consistency**     | Whether different users and services see the same, up-to-date view of the data                                          | Everyone sees the same like count              |
| **Maintainability** | How easy the system is to operate, debug, update, and extend over time                                                  | Adding a new feature without breaking uploads  |
| **Cost**            | Meeting the requirements without more servers, storage, network bandwidth, or engineering effort than necessary         | Not paying for ten servers when two are enough |
### Trade-offs: improving 1 qualities means making a trade-off
- adding a cache reduce database load and make faster reads, but cached data may become stale until it is refreshed or expires
- Adding replicas and redundancy improve performance and availability, but increase costs and makes the system trickier to operate

#### Understand trade-offs, decide which qualities matter, and be able to explain why we choose one over the other

## 7. Design evolve
### Simple designs (1 application server, 1 database) might suffice for small scale usage (~1000)
### As usage grows, different bottlenecks starts to appear: 
- Overloaded databases
- Slow serving time for images
- Background work delay users request

##### We add components to solve these problems:
	Database overloaded -> Add a cache or read replicas
	Images load slowly -> Add a CDN
	Background work delays requests -> Add a message queue

#### A good system design meets the current requirements, while still leaving room for scaling as requirements grow

## 8.  Why learn System Design

##### We make system design decision when building a software
Ex: The like feature
- Caching: Should the like count be cached?
- Synchronous or Asynchronous: should the update happen in the request, or push to a queue in the background?
- Traffic spikes: What happens if traffic suddenly spike?

#### Each decision comes with its trade-off. Understanding what, when and why we use a building blocks help
