# What is CAP theorm
    The CAP theorem (also called Brewer’s theorem) is a fundamental principle in distributed systems that explains the trade-offs you have to make when designing them.
    At a high level, it says:
    In any distributed data store, you can only guarantee two out of the following three properties at the same time:
    Consistency, Availability, Partition tolerance.
    1. The Three Properties
        1. Consistency (C)
            Every read receives the most recent write or an error.
            Think: “All nodes show the same data at the same time.”
            Example: If you update your profile picture, every user who loads your page sees the new picture immediately.
        2. Availability (A)
            Every request receives a (non-error) response, even if it might not be the most recent data.
            Think: “The system is always responsive.”
            Example: Even during issues, your request gets processed—but maybe with slightly stale data.
        3. Partition Tolerance (P)
            The system continues to operate despite network partitions (communication failures between nodes).
            Think: “We can survive if parts of the system can’t talk to each other.”
            Example: If a data center in New York loses connection to one in London, both parts of the system still run.
    2. The Core Trade-off
         When a network partition happens (and in large-scale systems, it will happen eventually), you must choose between:
            Consistency (C) → make all nodes agree before responding, but some requests will time out (hurt Availability).
            Availability (A) → respond immediately, even if data isn’t fully synchronized (hurts Consistency).
         You cannot have both C and A during a partition.
         Partition tolerance (P) is non-negotiable in distributed systems, so in practice, it’s about choosing CA or AP during a partition scenario.
    3. Real-World Examples
         CP systems (Consistency + Partition tolerance):
            Example: MongoDB (in certain configs), HBase
            Real world: Banking Systems, they might refuse requests during a partition to keep data consistent.
         AP systems (Availability + Partition tolerance):
            Example: Cassandra, DynamoDB, 
            Real world: Social media platform, they return posts with stale data of comments or likes but always available.
    4. Why It Matters
         When designing a large-scale system, CAP helps you answer:
            “What’s more important here—always having the latest data, or always being up?”
         Your choice affects user experience, latency, and data correctness.

# Scenario: A Distributed Chat App
   Imagine you’re building ChatterX, a WhatsApp-like chat system.
   Your servers are in New York and London, replicating messages between them so users see the same chats everywhere.
   1. Normal Operation (No Partition)
      User in New York sends “Hi” → stored in NY DB → replicated to London DB.
      User in London sees the message instantly.
         You have:
            C: Yes (data is in sync)
            A: Yes (system responds quickly)
            P: Yes (network working fine)
      Everything’s happy.
   2. Network Partition Happens
      A transatlantic cable issue breaks communication between NY and London servers.
      Now the two data centers cannot talk.
      Here’s where CAP kicks in: you must choose between Consistency and Availability.
         Option 1: CP (Consistency + Partition tolerance)
            You refuse to send/receive messages in London until it reconnects to New York. This keeps data consistent, but London users experience downtime.
            Trade-off: Data correctness > Uptime.
            User impact:
               London user tries to send “How are you?” → gets error: "Message not sent"
               Once partition heals, all messages resume correctly.
         Option 2: AP (Availability + Partition tolerance)
            You allow London users to send messages even without talking to New York. Messages sent in London won’t be visible in New York until the partition heals When it does, you must resolve conflicts (e.g., message order).
            Trade-off: Uptime > Perfect consistency.
            User impact:
               London user sends “How are you?” → appears instantly to other London users.
               In New York, those messages show up later or possibly out of order.
   3. Why You Can’t Have All Three
      During the partition:
         If you want Consistency + Availability → You’d have to magically fix the partition instantly, which is impossible in reality.
      Since P is unavoidable in real distributed systems, you must pick either C or A during the partition.

# Decomposition in microservice architecture
   How to Approach Decomposition
      Start from business capabilities → Use domain-driven design.
      Define bounded contexts → Clear boundaries for logic and data.
      Map data ownership → No shared write access.
      Design APIs/events for inter-service communication.
      Validate with use cases → Check if workflows are too chatty or complex.
      Test for independence → Can you deploy the service without touching others?
   1. By Business Capability (Domain-Driven Design — Bounded Contexts)
      Definition:
         Split services by what the business does, not by technical layers.
         Each service represents a full slice of functionality: its own logic, database, and API.
      Example: Ride-Hailing App (like Uber)
         Passenger Service → handles user profiles, ride history, preferences.
         Driver Service → manages driver registration, ratings, vehicle details.
         Trip Service → handles trip bookings, status, and pricing.
         Payment Service → processes payments and refunds.
      Why it works here:
         Each capability matches a separate business process.
         Teams can evolve each capability independently.
         Useful in large organizations where each area has a dedicated team.
   2. By Subdomain (Strategic DDD)
      Definition:
         Categorize domains into:
            Core — business differentiators
            Supporting — needed but not unique
            Generic — standard functionality
      Example: E-commerce
         Core Domain:
            Pricing Service → special dynamic pricing algorithm that differentiates you from competitors.
         Supporting Domain:
            Inventory Service → needed but not unique to your brand.
         Generic Domain:
            Authentication Service → standard login, could even be outsourced.
      Why it works here:
         Helps prioritize engineering effort:
         Most innovation in core services.
         Outsource or reuse generic services.
         Good for resource planning and prioritization.
   3. By Transactional Boundaries
      Definition:
         Group functionality so that operations requiring strong ACID consistency stay within one service.
      Example: Banking App
         Account Service → holds balance and processes withdrawals/deposits.
         Transfer between two accounts inside the same service = atomic DB transaction.
         Notification Service (for emails/SMS) is separate and can be async.
      Why it works here:
         Avoids expensive distributed transactions.
         Great for financial systems where correctness is critical.    
   4. By Team Ownership (Conway’s Law)
      Definition:
         Design services so each is fully owned by a single team — code, database, infrastructure.
      Example: Streaming Platform (like Netflix)
         Recommendations Team → owns Recommendations Service.
         Playback Team → owns Video Streaming Service.
         Billing Team → owns Subscription & Billing Service.
      Why it works here:
         Aligns architecture with organization structure.
         Reduces inter-team dependencies.
         Best for large organizations with many teams.
   5. By Data Ownership
      Definition:
         Each service owns and controls its own database. No service writes directly to another’s DB.
      Example: Food Delivery Platform
         Restaurant Service → owns restaurant menus DB.
         Order Service → owns orders DB.
         Delivery Service → owns delivery tracking DB.
      Why it works here:
         Prevents data coupling.
         Enables independent scaling and schema changes.
         Ideal when data integrity and autonomy are priorities.

# Strangler pattern(can publish the real-world example in spring boot)
   The Strangler Pattern (or Strangler Fig Pattern) is a software design pattern used to gradually replace a legacy system with a new one — without doing a full rewrite all at once.
   It’s named after the strangler fig tree, which grows around a host tree and eventually replaces it — just like the new system slowly "strangles" and replaces the old system over time.
   Why Use It?
      Because rewriting an entire legacy system from scratch is:
      Risky, Expensive, Time-consuming, Likely to fail due to complexity
   The strangler pattern allows teams to:
      -> Migrate incrementally
      -> Run legacy and new code side by side
      -> Deploy safely and iteratively
      -> Avoid big-bang release
   How It Works
      Introduce a Proxy or Facade
      Intercept all requests to the legacy system (e.g., via an API Gateway or router).
      Route Some Requests to the New System
      Start replacing specific functionalities (modules or endpoints) with new services.
      Expand the New System Over Time
      Gradually strangle the legacy system as more features are migrated.
      Retire the Legacy System
      Once all functionality has moved, the old system can be shut down.

   Real-Life Use Case: E-Commerce Application
      Problem
         You have a legacy monolithic e-commerce application with endpoints like:
            GET /users/{id}
            GET /products/{id}
            POST /orders
            GET /inventory/{sku}
         It’s hard to scale, Difficult to maintain, Risky to update, Blocking modernization efforts

      Transition Plan Using the Strangler Pattern
         Phase 1: Set Up a Proxy/Router Layer
         Introduce an API Gateway (e.g., NGINX, Kong, or Spring Cloud Gateway) in front of the monolith.
         All client requests go through this gateway.
            [Client]
               |
            [API Gateway] --> [Monolith]
         Phase 2: Extract a Microservice (e.g., Orders)
            You decide to extract the POST /orders functionality into a new microservice: OrderService.
            You update the API Gateway to route only /orders requests to the new service:
               [Client]
                  |
               [API Gateway]
                  |        \
                  |         \--> [OrderService]
                  \-----> [Monolith]
         Phase 3: Gradual Strangling of Other Modules
            Repeat the same for other bounded domains:
               /products → ProductService
               /inventory → InventoryService
               /users → UserService
            Now all functionality has been migrated and API Gateway routes to new microservices.
         Phase 4: Retire Monolith
            Once all features are migrated and stabilized:
               Monitor for edge-case usage, Switch off the monolith, Remove the legacy deployment

   Example spring boot code in API gateway:
      @Configuration
      public class GatewayConfig {

         @Bean
         public RouteLocator customRoutes(RouteLocatorBuilder builder) {
            return builder.routes()
                  // 10% to new order service
                  .route("new-order-service", r -> r
                     .path("/orders/**")
                     .weight("order-routing", 10)
                     .uri("http://localhost:8081"))
                  
                  // 90% to monolith for orders
                  .route("monolith-order-service", r -> r
                     .path("/orders/**")
                     .weight("order-routing", 90)
                     .uri("http://localhost:8080"))

                  // All other paths go to monolith
                  .route("monolith-other", r -> r
                     .path("/**")
                     .uri("http://localhost:8080"))

                  .build();
         }
      }

# Handling distributed transaction in microservices architecture
   When you deal with distributed transactions in a microservice architecture, you’re fundamentally addressing the challenge that no single ACID transaction can span all your services. Each service owns its data, has its own database, and scales independently.
   Let’s walk through the concepts step-by-step, focusing on what matters for large-scale system design.
      1. First clarify requirements
         Before choosing any distributed–transaction strategy, you must define:
            Functional requirements
               Do updates across services need to appear atomically?
               Can inconsistencies exist temporarily?
            Non-functional
               Latency tolerance?
               Failure tolerance (do you allow partial failure)?
               Scale expectations (number of operations/sec)?
         These drive the choice between strong coordination (rare) and eventual consistency (common).

      2. The big design trade-off
         Option A: Strong consistency (2PC / XA)
            Pros
               Looks like a normal ACID transaction.
            Cons (major)
               Coordinator becomes a SPOF, Network partitions break the system, Not cloud-native, hurts availability and throughput so most modern microservice architectures avoid it.
               Conclusion: Almost always avoided at FAANG scale.

         Option B: Eventual consistency with compensation
            This is the modern standard, there are two common patterns:
               Saga and Outbox patterns.

# Saga Pattern for distributed transaction, with explained 2-PC.
   Why the Saga Pattern Exists
      In a monolithic app, a single ACID transaction can span multiple operations easily — a rollback is trivial if something fails.
      In microservices, each service has its own database, so you cannot have a single distributed transaction (2PC is usually avoided because of complexity and performance costs).

      Understanding Two-Phase Commit
         The Two-Phase Commit protocol (2PC) is a widely used pattern to implement distributed transactions. We can use this pattern in a microservice architecture to implement distributed transactions.
         In a two-phase commit protocol, there is a coordinator component that is responsible for controlling the transaction and contains the logic to manage the transaction.
         The other component is the participating nodes (e.g., the microservices) that run their local transactions:
         As the name indicates, the two-phase commit protocol runs a distributed transaction in two phases:
            Prepare Phase – The coordinator asks the participating nodes whether they are ready to commit the transaction. The participants returned with a yes or no.
            Commit Phase – If all the participating nodes respond affirmatively in phase 1, the coordinator asks all of them to commit. If at least one node returns negative, the coordinator asks all participants to roll back their local transactions.
         Problems With 2PC
            Although 2PC is useful to implement a distributed transaction, it has the following shortcomings:
               The onus of the transaction is on the coordinator node, and it can become the single point of failure.
               All other services need to wait until the slowest service finishes its confirmation. So, the overall performance of the transaction is bound by the slowest service.
               The two-phase commit protocol is slow by design due to the chattiness and dependency on the coordinator. So, it can lead to scalability and performance issues in a microservice-based architecture involving multiple services.
               Two-phase commit protocol is not supported in NoSQL databases. Therefore, in a microservice architecture where one or more services use NoSQL databases, we can’t apply a two-phase commit.
      Problem:
         How do you keep data eventually consistent across services when one business process spans multiple services?
      Solution:
         Use a Saga — a sequence of local transactions where each step updates its own DB and publishes an event for the next step.
         If something fails, you run a compensating transaction to undo the previous steps.

   2. Two Saga Execution Styles
      A. Choreography (Event-driven)
            No central controller.
            Each service:
               Listens for an event -> Executes its local transaction -> Publishes a new event for the next service.
         Pros: Simple, scalable, no single point of control.
         Cons: Harder to track, debugging flows is tricky, business logic spread across services.
         Example (Order Service → Payment Service → Inventory Service):
         OrderCreated → PaymentService charges → emits PaymentCompleted → InventoryService reserves stock → emits InventoryReserved.

      B. Orchestration (Central controller)
         A dedicated Saga orchestrator service tells each service what to do.
         The orchestrator:
            Sends a command to a participant -> Waits for success/failure -> Decides next step or triggers compensations.
         Pros: Centralized logic, easier to monitor and change.
         Cons: Orchestrator can become a bottleneck or overly complex.

   3. Compensation Logic
      If one step fails:
         You cannot roll back with ACID, so you write compensating transactions to reverse changes.
         It’s not an automatic rollback like in a traditional ACID database transaction.
         Instead, it’s an application-level “manual undo” — a new transaction that reverses the business effect of an earlier step.
      Example
         Imagine an e-commerce flow:
            Payment Service charges a user’s credit card.
            Inventory Service reserves items.
            Shipping Service prepares shipment.
         Now suppose step 3 (shipping) fails.
         We can’t just “rollback” the entire transaction automatically — because:
            Payment was already confirmed through an external provider.
            Inventory reservation already changed its database state.
            There’s no single global transaction spanning all systems.
         So, we emit compensating events:
            Payment Service → “Refund payment”
            Inventory Service → “Release inventory”
         Each of these is a forward transaction that semantically undoes what was done before.
      How compensating events differ from rollback:
         Feature	      Rollback (ACID)	               Compensating Event (Saga)
         Scope	Local    (single database)	               Distributed (across services)
         Mechanism	   Automatic undo by DB engine	   Explicit business logic defined by developers
         Timing	      Immediate (atomic transaction)   Asynchronous (may take seconds or minutes)
         Guarantee	   Strict atomicity	               Eventual consistency
         Example	      SQL transaction rollback	      Payment refund, inventory release

   4. Design Considerations
      Idempotency: Retrying events shouldn’t cause duplicate changes.
      Message delivery guarantees: Use at least once with idempotency or exactly once where possible.
      Timeouts: Saga must handle cases where a service is slow or non-responsive.
      Monitoring & Tracing: Distributed tracing (e.g., OpenTelemetry) is critical to debug multi-service workflows.
      Failure handling policy: Decide if partial success is acceptable or you must always fully rollback.

   6. When to Use Saga
      Long-running, multi-step business transactions.
      Strong consistency not required — eventual consistency acceptable.
      2PC is too slow or complex for your system’s scale.
      Rule of Thumb for Choosing:
         If your workflow...	                                 Choose...
         Has ≤3 steps, linear, simple success/failure	         Choreography
         Involves >3 services, branching logic, or timeouts	   Orchestration
         Needs real-time observability or replayability	      Orchestration
         Prioritizes loose coupling & event-driven scalability	Choreography
         Requires human-in-the-loop or manual compensations	   Orchestration

    7. Why Sagas Can’t Give You Strong Consistency
         Each step commits independently in its own database.
         There’s no global transaction coordinator.
         Events are asynchronous, possibly reordered, retried, or delayed.
         Compensation happens after a failure, not during a single atomic commit.

# CQRS pattern for handling read/writes in microservices architecture
   The CQRS (Command Query Responsibility Segregation) pattern in microservices separates read (query) and write (command) operations into distinct models, allowing for independent scaling, optimization, and development, improving performance by using optimized databases for reads (like NoSQL) and writes (like relational), and syncing them via events, though it adds complexity and introduces eventual consistency(Not good for models where strong consistency is needed).

   How it Works in Microservices
      Client Request: 
         A user sends a command (e.g., "place order") or a query (e.g., "view orders") via an API Gateway.
      Command Side: 
         The command goes to the write service, which validates, processes, and saves it to the write database (e.g., PostgreSQL).
      Event Publishing: 
         After saving, the write service publishes an event (e.g., OrderPlacedEvent) to a message broker (like Kafka).
      Query Side: 
         Event handlers in the read service subscribe to these events and update their optimized read database (e.g., Cassandra, Elasticsearch).
      Data Retrieval: 
         The client sends queries to the read service, which quickly returns data from its specialized view.    

   1. The Core Idea
      In most systems, the same model is used for:
         Commands (writing/updating data)
         Queries (reading data)
      With CQRS:
         Command model handle state changes (Create, Update, Delete) using a dedicated write model and database.
         Query model handles reads, retrieve data using a separate query model, often denormalized and optimized for specific views, potentially using different database technologies.
         They can have different data stores, schemas, and optimizations.

   2. Why CQRS in Microservices?
      Microservices often:
         Have highly uneven read/write loads (e.g., 90% reads, 10% writes).
         Must support event-driven eventual consistency between services.
      CQRS:
         Decouples reads from writes → lets each evolve independently.
         Works well with event sourcing and materialized views for performance.

   3. How It Works in Microservices
      A. Command Side
         Receives commands (“CreateOrder”, “UpdatePaymentStatus”).
         Applies business logic + validations.
         Stores the change in the write database.
         Publishes an event (e.g., OrderCreated, PaymentUpdated).
      B. Query Side
         Subscribes to those events.
         Updates read-optimized databases or materialized views.
         Serves read requests directly from those optimized views.
         Example: E-commerce Order Service
      Write path:
         POST /orders → Command handler validates request → saves to orders DB → publishes OrderCreated.
      Read path:
         GET /orders/{id} → Query handler looks up pre-joined, denormalized view in read DB (maybe Redis or Elasticsearch).

   4. Benefits in Microservices
      Performance: 
         Read side can be denormalized for fast queries; write side can be normalized for integrity.
      Scalability: 
         Can scale reads and writes independently.
      Flexibility: 
         Different storage tech per side (e.g., Postgres for writes, Elasticsearch for reads).
      Separation of concerns: Business logic is isolated from read optimizations.

   5. Trade-offs / Challenges
      Eventual consistency: 
         Read side lags behind writes → not suitable if you need real-time strict consistency.
      More moving parts:
         Requires an event bus, message handling, multiple DBs.
      Data duplication: 
         Read DB often stores derived, redundant data.
      Complexity in small systems: Overkill if read/write models are simple.

   6. When It’s a Great Fit
      Large-scale microservices with very high read volumes.
      Systems where read models differ significantly from write models.
      Event-driven architectures already in place (Kafka, RabbitMQ, etc.).
      Need to optimize independently for transactional integrity (writes) and query performance (reads).

# Eventually any message broker will have to write on read database also to make data consistent, anyway write is going to happen on read-only database also, then how is it optimized for read queries
   In CQRS, the read database also gets writes (via events) — so how is it actually “optimized for reads” if writes still happen?
   Let’s break it down carefully.

   1. Why Read DB is Still “Read-Optimized”
   The optimization comes from schema design + storage technology choices, not “no writes”.
      Denormalization:
         Instead of normalized relational schema, read DB stores pre-joined, pre-aggregated views.
         Example:
            Write DB stores Orders, OrderItems, Products separately.
            Read DB stores a single OrderView doc: {orderId, customerName, items: [{name, price}]}.
            Querying one order = 1 lookup instead of 3 joins.

      Indexes for reads:
         Read DB is heavily indexed for access patterns (search by userId, orderId, date range).
         In a single DB system, too many indexes slow down writes; in CQRS, this isn’t a problem because writes on read DB are just event-driven updates.
      Choice of storage:
         Read DB can be NoSQL (MongoDB, Elasticsearch, Redis) → optimized for queries/search.
         Write DB might stay relational for transactions.
         Different engines per side = best of both worlds.
      Scale-out reads:
         Since read DB doesn’t need ACID semantics, you can easily replicate and shard it horizontally for queries.
         Even if events are writing updates, reads dominate and replicas can absorb that load.

# Databsase optimizations that is done for read only databases
   When we say “read-optimized DB,” we’re really talking about how its schema, indexing, storage engine, and infra are tuned to serve queries efficiently, at the cost of slower/more complex writes.
   1. Schema Design Optimizations
      Denormalization
         Instead of normalized relational models, data is flattened.
            Example:
               Write DB: Orders, OrderItems, Products tables.
               Read DB: Single OrderView doc:
                  {
                     "orderId": 123,
                     "customer": "Alice",
                     "items": [
                        {"product": "Phone", "price": 799},
                        {"product": "Case", "price": 19}
                     ]
                  }
         Querying GET /orders/123 = 1 lookup, no joins.
         Trade-off: Redundant data → needs rebuilding on updates.
      Pre-computed aggregates
         Store results of common queries (like “total orders by customer” or “average rating”).
         Saves you from recalculating on the fly.
      Materialized views
         DB-managed denormalized tables that refresh from base tables (in Postgres, Oracle, etc.).

   2. Indexing Optimizations
      Heavy indexing (in write DB, too many indexes kill write perf, but in read DB that’s fine):
         B-Tree indexes for equality/ordering queries.
         Bitmap indexes for boolean/categorical queries.
         Full-text search indexes (Elasticsearch, Postgres GIN) for search-heavy reads.
         Covering indexes so queries can be satisfied from the index alone (no table lookup).
         Composite indexes tuned for common query patterns:
         Example: INDEX (customer_id, created_at DESC) to fetch recent orders by user fast.

   3. Storage-Level Optimizations
      Column-oriented storage (e.g., Redshift, ClickHouse, Cassandra wide-rows):
         Great for analytical queries scanning specific columns.
         Read-only DBs often use column stores because they compress well and are fast for aggregates.
      Memory-first storage (Redis, Memcached):
         For super-low latency lookups.
         Sacrifices durability/transactionality but excellent for cached read models.
         Sharding & partitioning tuned for query access patterns:
         Example: Partition orders by customer_id so GET /orders?customerId=X is always local.

   4. Infrastructure Optimizations
      Read replicas:
         Multiple DB replicas serving queries, scaled horizontally.
         Writes still flow to primary, but reads scale almost linearly.
      Event-driven read stores:
         Updates happen asynchronously via an event bus → keeps reads cheap and decoupled from write pressure.
      Caching layers:
         Query results cached in Redis/Elasticache for hot queries.
         Especially useful for frequently accessed but rarely updated data.

   5. Caching Layers
      Distributed Caching: Use Redis or Memcached to store frequently accessed results in memory.
      Cache-Aside Pattern: The application checks the cache first; if the data is missing (cache miss), it fetches it from the read DB and populates the cache for future use.
      Pre-warming: Periodically populate the cache with "hot" data (e.g., top-selling products) before users even request it, especially during peak traffic periods.

   6. Example — E-commerce Orders
      Without optimization (write DB, normalized):
         SELECT o.id, o.created_at, u.name, p.name, i.qty, i.price
         FROM orders o
         JOIN users u ON o.user_id = u.id
         JOIN order_items i ON i.order_id = o.id
         JOIN products p ON p.id = i.product_id
         WHERE o.id = 123;

         Requires 3 joins.
         Needs multiple indexes (orders.user_id, items.order_id, products.id).
         Latency: 200–300ms at scale.
      With read-optimized DB:
         OrderView: {
            "id": 123,
            "created_at": "2025-08-15T12:00:00Z",
            "user": "Alice",
            "items": [
               {"name": "Phone", "qty": 1, "price": 799},
               {"name": "Case", "qty": 1, "price": 19}
            ]
         }
         Query = 1 key lookup (orders:123 in Redis, or single doc in Mongo/Elastic).
         Latency: 5–20ms.
         Read DB can be replicated ×N for parallel reads.

# What is denormalization 
   1. What is Normalization?
      In relational databases.
         Normalization = splitting data into multiple related tables to eliminate redundancy and enforce consistency.
         Example:
            Orders(order_id, user_id, created_at)
            Users(user_id, name, email)
            Products(product_id, name, price)
            OrderItems(order_id, product_id, qty)
      This ensures:
         No duplicate data.
         Updates affect only one place.
         Strong data integrity.
         But… queries often require joins across multiple tables → slower at scale.

   2. What is Denormalization?
      Denormalization = intentionally combining data from multiple normalized tables into one table or document to make reads faster.
      You duplicate some data.
      You pre-compute joins/aggregates.
      You sacrifice write simplicity for read performance.

   3. Example
      Normalized (3NF schema):
            Orders:      order_id | user_id | created_at
            Users:       user_id  | name | email
            OrderItems:  order_id | product_id | qty
            Products:    product_id | name | price
         Query: "Get order with user name and items" → requires 3 joins.
      Denormalized (read-optimized):
         OrderViews:
            order_id | created_at | user_name | items[]
            Sample row (or document):
               {
                  "order_id": 123,
                  "created_at": "2025-08-16T12:00:00Z",
                  "user_name": "Alice",
                  "items": [
                     {"product": "Phone", "price": 799, "qty": 1},
                     {"product": "Case", "price": 19, "qty": 1}
                  ]
               }
         Query: "SELECT * FROM OrderViews WHERE order_id=123" → 1 lookup, no joins.

   4. Why Do We Denormalize?
      Faster reads: no expensive joins.
      Pre-aggregated results: analytics queries are instant.
      Optimized for scale: works well with NoSQL/document stores.
      Better caching: full object fetched at once.

   5. Trade-offs
      Pros:
         Queries 5×–20× faster.
         Scales horizontally (good for microservices).
      Cons:
         Redundant data (user name stored in many orders).
         Update anomalies: if user name changes, all OrderViews need updating.
         Bigger storage footprint.
         Eventual consistency: read DB may lag behind write DB.

# How indexing makes write operations slow
   https://www.navicat.com/en/company/aboutus/blog/1765-the-impact-of-database-indexes-on-write-operations.html   

# Scale from zero to millions
   https://bytebytego.com/courses/system-design-interview/scale-from-zero-to-millions-of-users
   Use Multiple servers and Load balancing:
   Database Replication:
      Master slave
   Caching:
   CDN:
      CDN(content-delivery-network) does caching but all those who performs caching are not CDN.
   Datacentre:
   Messagin Queue:
      RabbitMQ, kafka
   Database scaliling:
      vertical vs horizontal
      Database sharding

# CDN
   A Content Delivery Network (CDN) is a globally distributed network of servers that delivers web content (like images, videos, JavaScript, CSS, and HTML) to users based on their geographic location.
   Instead of fetching content directly from the origin server (which may be far away and slow), a CDN caches and serves the content from a nearby edge server, improving speed, reliability, and availability.

   Key Features of a CDN:
      Caching & Distribution
         Popular/static content is stored in servers located around the world (called Points of Presence, or PoPs).
         When a user requests content, it comes from the nearest PoP.
      Reduced Latency
         Shorter physical distance between user and server means faster load times.
      Scalability
         CDNs handle huge amounts of traffic, especially during traffic spikes (e.g., product launches, live sports).
      Reliability & Redundancy
         If one server goes down, another server in the network can serve the request.
      Security Enhancements
         Protection against DDoS attacks, bot mitigation, and secure TLS delivery.

   Example:
      Without a CDN:
         A user in India requests a video hosted on a server in the U.S. → Long distance → Higher latency.
      With a CDN:
         The video is cached on a CDN server in Mumbai → The user gets it locally → Much faster.
   Popular CDNs:
      Cloudflare, Akamai, Amazon CloudFront, Google Cloud CDN, Fastly
   
   Step-by-Step: How a CDN Works
      1. DNS Resolution & Routing
         When you visit a website that uses a CDN:
            Your browser looks up the domain (e.g., example.com) in DNS.
            Instead of pointing directly to the origin server, the DNS routes the request to the nearest CDN edge server based on:
               Geographic proximity
               Network conditions (e.g., congestion, latency)
               Load balancing policies
         This process ensures you’re connected to the best-performing server for you.

      2. Edge Servers & Caching
         Each CDN edge server stores cached copies of content:
            Static content (images, CSS, JS, videos)
            Sometimes dynamic content (with smart caching rules)
         If the requested content is already cached at the edge → it’s served instantly (called a cache hit).
         If not cached (cache miss) → the edge server fetches it from the origin server, stores it locally, and serves it to the user.

      4. Content Invalidation & Freshness
         Since content changes, CDNs use:
            Cache expiration (TTL) → content automatically expires after a set time.
            Manual invalidation → site owners can purge outdated files.
            Versioned URLs → e.g., /style.v2.css ensures browsers/CDNs fetch the new file.

      5. Security
         Modern CDNs add a security layer in front of the origin:
         DDoS mitigation (absorbs massive attacks across global servers)
         WAF (Web Application Firewall) rules
         Bot filtering & rate limiting

# Database scailing(vertical vs horizontal)
   Vertical Scaling (Scale Up)
      Add more resources (CPU, RAM, faster disks) to a single database server.
      Pros:
         Simplicity: No app-level changes. Your system sees one database instance.
         Strong consistency: Transactions are easy because everything is in one place.
         Low latency: Data is local, so reads/writes are fast.
      Cons:
         Hardware limits: CPUs and memory can only go so high — eventually you hit a ceiling.
         Single point of failure: If the DB crashes, everything goes down.
         Cost: High-end machines are disproportionately expensive compared to commodity hardware.
      Vertical Scaling (Scale Up) — Real-World Use Cases
         You’ll see this where simplicity and strong consistency are more important than massive scale.
         Startups / MVPs
            Example: A SaaS startup using Postgres on a single RDS instance.
            Why: Easier to maintain, fast iteration, and less DevOps overhead.
            Switching to horizontal scaling too early = over-engineering.
         Transactional Systems (OLTP) with strict consistency
            Example: Banking systems or ERP software often run on high-end Oracle/SQL Server boxes.
            Why: Strong ACID transactions are critical; scaling vertically avoids distributed consistency headaches.
         Internal Company Tools
            Example: A company dashboard with <1000 employees.
            Why: Traffic is predictable, no need to shard or complicate the architecture.

   Horizontal Scaling (Scale Out)
      Add more database servers and distribute the data across them. Horizontal scaling focuses on partitioning data, distributing load and handling failures gracefully.

      SQL with sharding
         Traditional SQL databases were not designed for horizontal scaling, but it can be done with careful design.
         MySQL/Postgres + sharding key (e.g., user_id)
         Read replicas for scale, More operational complexity
         UserID % N → shard

         Problems with SQL.
            SQL joins across shards (biggest problem)
               Same-shard join
                  Fast, normal SQL join
               Cross-shard join are very expensive which is one of the reason why SQL dbs are not for horizontal scailing.
            Transactions in sharded SQL
               Single-shard transaction
                  ACID guarantees preserved
               Multi-shard transaction
                  Extremely complex
               Requires Two-phase commit (2PC), Distributed lock which introduces latency.

      NoSQL (easy horizontal scaling)
         NoSQL systems were built from day one to scale horizontally. eg-> DynamoDB, Cassandra, Bigtable
         Partition key (NoSQL equivalent of shard key)
            Every record has:
               Partition key → determines shard
               Optional clustering key → order within shard
            Example:
               Partition key: user_id
               Clustering key: timestamp

         Hash-based sharding (default)
            node = hash(partition_key)
            Uniform distribution, automatic placement and no application logic needed
         
         Consistent hashing (critical concept)
            Instead of hash % N, NoSQL uses consistent hashing because adding and removing nodes requires rebalancing of the whole cluster which is not good and consistent hashing reduces the rebalancing to 1/N% of nodes.
         
         Hot partitions (biggest NoSQL risk)
            Bad partition key → one shard overloaded.
            Example:
               partition_key = country
               Major traffic hits one node and causes a specific shard to recieve all the reads(HOT).

            Mitigations
               Add random suffix, Composite keys, Time bucketing.

      Pros:
         Virtually unlimited scale: Just add more servers.
         Cost-efficient: Commodity machines instead of one super machine.
         Fault tolerance: One node failing doesn’t necessarily kill the system.
      Cons:
         Complexity: Data partitioning (sharding) and replication logic are hard.
         Consistency trade-offs: Especially in distributed systems (CAP theorem).
         Latency: Cross-node queries can be slower.
      Horizontal Scaling (Scale Out) — Real-World Use Cases
         Chosen when you need web-scale: high throughput, large datasets, or global distribution.
         Social Media Platforms
            Example: Facebook, Twitter, Instagram → shard user data across many MySQL/Postgres instances.
            Why: Billions of users, can’t fit on one machine. Horizontal scaling allows spreading load.
         E-Commerce
            Example: Amazon shards product catalog & orders across multiple databases.
            Why: Millions of concurrent buyers/sellers, huge transaction volume.
         Content Delivery & Streaming
            Example: Netflix, YouTube use horizontally scaled NoSQL (like Cassandra, DynamoDB) for metadata and caches.
            Why: Need low-latency lookups at massive scale, distributed globally.
         Big Data / Analytics (OLAP)
            Example: Data warehouses (Snowflake, Google BigQuery, Hadoop, Spark).
            Why: Data sizes in petabytes, horizontal scaling across clusters is the only option.


   When to choose what?
      Vertical scaling is good early on:
         Fewer users, simpler ops.
      Horizontal scaling becomes necessary when:
         DB writes/reads exceed single-machine throughput
         You need high availability
         Data size > single machine’s disk/memory

# Database sharding
   Database sharding = splitting a large database into smaller, independent parts (shards), each hosted on a different server.
   Each shard contains a subset of the data, and together they make up the full dataset.
   So instead of one massive DB that stores everything, you run multiple smaller DBs in parallel.
   Why Shard?
      A single DB server can only handle so many queries/sec, storage, and connections.
   Sharding spreads the load across servers:
      More storage capacity
      More read/write throughput
      Less contention on locks

   Common Sharding Strategies:
      Range-based Sharding
         You divide your dataset into contiguous ranges of values and assign each range to a shard (database instance).
            Example (sharding by user_id):
               Shard 1 → user_id 1–100M
               Shard 2 → user_id 100M–200M
               Shard 3 → user_id 200M–300M
            Each shard is a full database containing only its assigned rows.
         How Queries Are Routed
            When a request comes in:
               The shard key (e.g., user_id) is extracted from the query.
               A lookup table or range map is consulted:
               user_id=157M → falls into shard 2.
               The query is sent only to that shard.
               If the query doesn’t include the shard key (e.g., SELECT * FROM users WHERE email=...), the system must:
                  Do a scatter-gather (query all shards in parallel, merge results), or
                  Maintain a global index (slower writes, faster lookups).
         Advantages
            Simplicity: Easy to implement, intuitive to reason about.
            Range queries are efficient:
               Example: SELECT * FROM orders WHERE order_id BETWEEN 1000 AND 2000 → can be answered by 1 shard.
               Predictable: Routing is deterministic and doesn’t require hashing functions.
         Disadvantages
            Hotspot problem: If shard key is monotonically increasing (like auto-increment IDs or timestamps), all new inserts go to the “last” shard → that shard becomes overloaded.
            Imbalanced load: Some ranges may have more “active” users/data than others.
            Resharding cost: Splitting/merging ranges can be expensive when shards grow unevenly.
         Real-World Mitigations
            Use non-monotonic keys: Instead of sequential IDs, use distributed ID generators (like Twitter’s Snowflake, UUIDs with randomness) to spread inserts.
            Pre-split ranges: Anticipate growth by creating many small ranges upfront.
            Auto-splitting: Monitor shard sizes and split ranges dynamically (MongoDB does this with chunks).
            Hot user isolation: Move very active accounts to dedicated shards (common in SaaS).
         Example Use Cases
            Time-series databases (metrics, logs): Often shard by time ranges (e.g., daily partitions).
            Logs where major search operation are done in a time range.
            E-commerce orders: If order IDs are randomized, range sharding works well for order history.
            
      Hash-based Sharding:
         Instead of dividing data into continuous ranges, we apply a hash function to the shard key and use the result to decide which shard the data belongs to.
            Example (sharding on user_id with 4 shards):
               shard_id = hash(user_id) % 4
               If user_id=12345 → hash(12345) % 4 = 1 → goes to Shard 1
               If user_id=98765 → hash(98765) % 4 = 3 → goes to Shard 3
            This ensures a fairly even distribution of records across all shards.
         How Queries Are Routed
            The app (or router middleware) computes the hash of the shard key.
            Query is sent only to the shard responsible for that hash value.
            If the query doesn’t have the shard key → same issue as range-sharding: scatter-gather or global index.
         Advantages
            Even distribution of data: Prevents hotspots if shard key is well chosen.
            Good for high write throughput: New inserts get spread randomly across shards.
            Simple to implement: Hash functions are lightweight and deterministic.
         Disadvantages
            Range queries are inefficient:
               Example: SELECT * FROM users WHERE user_id BETWEEN 1 AND 1000 → those users could be on any shard, requiring scatter-gather.
            Resharding pain: Adding/removing shards changes the modulo (% N). That means most data has to be moved (big operational challenge).
            Shard key selection is critical: Poor choice → uneven load (e.g., if many queries don’t use the shard key).
         Real-World Mitigations
            Consistent Hashing: Instead of % N, use a hash ring to minimize data to (% 1/N) movement when shards change.
            Pre-sharding with buckets:
               Example: Instead of directly hash(user_id) % 4, compute hash(user_id) % 1024.
               Then map those 1024 buckets → actual shards.
               Adding a shard only requires remapping some buckets.
               Composite keys: Combine fields to reduce skew (e.g., hash(user_id, region_id)).
         Example Use Cases
            Social media platforms:
               Twitter shards tweets by user_id using hash → balances hot/warm/cold users.
            E-commerce:
               Product catalog entries spread by product_id to distribute load.
            Cassandra / DynamoDB:
               Use partition keys with hash functions (MurMur3 in Cassandra) to assign rows to nodes.
            Redis Cluster / Memcached:
               Use hash-based partitioning to spread keys across servers.
         Summary:
            Hash-based sharding is great for evenly distributing load.
            But it’s bad for range queries and complicated to reshard unless you use consistent hashing or bucket indirection.
      Directory / Lookup Service
         Use a metadata service to map keys → shard.
         Pros: Flexible, can rebalance easily.
         Cons: Extra infrastructure overhead.
   Trade-offs
      Joins are hard: If your query needs data across shards, you need app-level joins or scatter-gather queries.
      Resharding is painful: Adding/removing shards often requires moving huge amounts of data.
      Consistency: If you shard + replicate, you need to decide how to handle conflicts.
   Real-world Examples
      Instagram → Sharded Postgres by user ID.
      Twitter → Shards Tweets DB by user ID.
      MongoDB → Built-in sharding support with config servers + routers.
      Google Spanner → Automates sharding + replication globally.

   What sharding does NOT solve
      Cross-shard joins are hard
      Global transactions are complex
      Strong consistency is harder
      Operational complexity increases

# Consistent hashing
   In a normal situation adding a new node for storing rows will change the mod value of database from n -> n+1
   Earlier for a row with id 5 will get it's node value as f(5) % n = 2, but not it will become f(5) % n+1 = 1
   This results in rebalancing the entire N rows, here comes the need of rebalancing which aims for rebalancing only 1/n percentage of rows.
   https://bytebytego.com/courses/system-design-interview/design-consistent-hashing

   Concept of Weighted nodes is that stronger machines get more virtual nodes so nodes with more weight (Virtual nodes) automatically receive more traffic.
   Replication with consistent hashing
      Most systems add replication on top for fault tolerance(if a node goes down) and high availability.
      Common strategy
         Store key on N consecutive nodes on the ring
         Example:
            Replication factor = 3, the data of the key will be replicated to other 2 nodes on the ring.
   
   After finding the position of the key in the hash ring, how is the node position calculated?
      Nodes are hashed ahead of time and stored in a sorted ring. After hashing the key, we perform a successor lookup to find the first node clockwise. If none exists, we wrap around to the first node.
      Suppose there are N nodes initially, then hash(node) of every node is stored in a sorted data structure like (sorted map, B-Tree or array). Now when the hash(key) is calculated this hash is used as a binary search or tree lookup to find the node with value just greater then this hash, this is the node that stores the data.

   How to mitigate Collisions and Hot-keys?
      Hash collisions
         Two different items produce the same hash value:
            key ↔ key collision | vnode ↔ vnode collision | key ↔ vnode collision
            In theory this is possible but in practice it depends on hash size.
         Key-Key:
            Correctness is not broken but load may increase slightly on the node, with 32 or 64 bit hash space this genrally doesn't occur.
         Node-Node:
            One vnode is effectively lost which causes slight load imbalance, so Re-hash with a salt or accept it(rare)
         Key-Node:
            Key belongs to that node which means no ambiguity and no special handling required.
      
      Hot keys (the real killer)
         What is a hot key?
            A single key receives disproportionate traffic for example -> Celebrity user profile | Trending hashtag | Popular product Id.
            Consistent hashing does NOT solve hot keys.
         Hot key mitigation strategies.
            Key sharding
               distribute the key data across node, this is complex.
            Read replication (most common)
               Allow replica read
                  Primary handles writes and reads are spread across replicas, depends on the replication factor.
            Caching above the ring
               Add a cache layer: CDN | In-memory cache | Application cache.
      
      TODO:
         Compare consistent hashing vs rendezvous hashing

# URL shortner design
   Design a URL shortening tool that shortens the long URL like https://www.youtube.com/jscoijoisdjci93999 to something like tinyUrl/8jKlP12, this should be unique for every long URL.

   Clarify requirements:
      Core functionality: 
         Do we only need to shorten long URLs and redirect short ones back to the original? Or do we also want features like analytics (click counts, user-based tracking)?
      Scale: 
         How many URLs do we expect to shorten per day? How many redirection requests per second (RPS)?
      Availability:
         Does the service need to be globally distributed with low latency, or can we focus on a single region first?
      Expiration: 
         Do shortened URLs expire, or are they permanent?

   High-Level Design (baseline: MVP)
      For a minimal service, we need:
         API endpoints:
            POST /shorten → returns short URL
            GET /{short_code} → redirects to long URL
         Mapping storage:
            A database that maps short_code → original_url.
         ID generation:
            Each shortened URL needs a unique short code.

   Components
      Load balancer → distribute requests
      Application servers → handle API + redirect logic
      Database → store mappings
      Cache (Redis/Memcached) → speed up redirects for hot URLs
      CDN → optional, for global performance if RPS is very high
      Options: base62 encoding of an auto-incrementing ID, or random string generation with collision detection.

   Requirment analysis:
      Total how much user requests do we need to handle?. Suppose 10M requests come every day and we need this service for let's say next 100 years.
      10M*365*100 = 365B request in total.

   Strategy:
      To handle such large amount of request within 7 characters we need a big number as a base.
      Total character we can use:
         0-9 10
         a-z 26
         A-Z 26
         Total 62 characters can be used so, pow(62,0) + pow(62,1)... + pow(62,n) >= 365B
         On calculating we found out that n = 7 meets our condition, this 7 has nothing to do with short URL 7 characters.
      Now to map these Long URL to a consistent 7 characters short URL, we need a hash value for every Long URL.
         HashFunction:
               Long URL A  ---hashf(n)---> 2os8Nla
               Long URL B  ---hashf(n)---> PmaHb98
            We have two hash functions here SHA and MD5 but there is a problem with both:
               MD5 generates a 128 bit long hash, which means 16 bytes.
               bits need to make a character = 4bits
               128/4 = 32, which means hashcode will be of 32 characters, but we need a hashcode of 7 characters only.
               same is the case for SHA.
            This won't work we need a different approcah.
         Base 62:
            0-9 1-9
            a-z 10-35
            A-Z 36-62
            We can convert any number with any base to any number with any base, suppose you have a base 10 number 1000 it's base 62 equivalent will be g8, we'll do padding wit @ in case of a character has length less than 7.
            So here g8 -> g8@@@@@

   Data storage:
      Schema (Relational DB Example)
         If we use something like PostgreSQL/MySQL:
            Table: url_mapping
               Column	      Type	      Notes
               id	BIGINT      PK	         Auto-increment (optional, if using sequential IDs)
               short_code	   VARCHAR(10) UNIQUE	Encoded short ID (Base62, etc.)
               original_url	TEXT	      The full URL
               created_at	   TIMESTAMP	For TTL / expiration
               expires_at	   TIMESTAMP	Optional, for expiring links

         Lookup path: SELECT original_url FROM url_mapping WHERE short_code = ?;
         Indexing: Add an index on short_code for O(logN) or better lookups.
         In case of distributed systems we can use an UUID for uniquely generating a new Id instead of using auto-increment ID.

      NoSQL Option (for Scale)
         If we expect billions of URLs:
            Key-Value Store (DynamoDB, Cassandra, Redis for hot keys):
               Key = short_code
               Value = original_url (+ metadata)
         Advantage:
         O(1) lookups, horizontally scalable.
         No schema migrations.
      
   Caching:
      Put Redis in front of DB for hot URLs.
         Example: When user hits /abc123, check Redis first.
         Cache miss → fetch from DB, populate cache.
      TTL in cache can be short (e.g. 24h) since hot URLs get hit repeatedly.

# Design a key-value store
   https://bytebytego.com/courses/system-design-interview/design-a-key-value-store
   Better explanantion:
      Persistence, Scailing, Replication, Consistency, Failure handling.    
      https://dev.to/zeeshanali0704/design-a-key-value-storage-n88
   Scailing
      Distributed database
         -> Horizontal scaling
         -> CAP theorm (we picked AP)
      Data partioning
         -> Consistent hashing
      Data Replication
         -> Pick a replication factor N
   Consistency 
      As we are picking high availability we will go for eventual consistency
      Eventual Consistency
         -> Write on a node will be synced to replica nodes, meanwhile reads can have stale data and that's ok.
      Data versioning
         -> Vector locks
   Caching
      Keep hot keys in memory
      Use LRU or LFU eviction
   Failure Detection
      -> Gossip Protocol
   Handling Failures
      Temporary failure
         -> Hinted Hnadoff
      Permanent Failure
         -> Merkel tree

# Quorum consensus
   In a replicated system, each piece of data is stored on N replicas.
   A quorum is the minimum number of replicas that must participate in a read or write for the operation to be considered successful.
   The key rule:
      R+W>N
   Where:
      N = replication factor (total replicas per key).
      W = number of replicas that must acknowledge a write.
      R = number of replicas that must respond to a read.
      If R + W > N, at least one replica in common will always have the latest write, ensuring strong consistency.

   Example
      Suppose N=3 replicas per key.
      If W=2 and R=2:
         A write must reach at least 2 replicas.
         A read must check 2 replicas.
         Since R+W=4 > N=3, there is guaranteed overlap → read sees the latest value.
      If W=1 and R=1:
         Fastest, highly available.
      But R+W=2 ≤ N=3 → may return stale data.

   Why quorum works
      Quorum consensus guarantees:
         Strong consistency if R+W > N.
         Availability if either R or W is low.
         Tunability: applications can pick trade-offs depending on use case.

   Types of quorums
      Write quorum (W): how many replicas must confirm before write is accepted.
      Read quorum (R): how many replicas must reply before returning value.
      Intersection property: ensures every read intersects with the latest successful write.

   Trade-offs
      High W, low R: Optimized for read-heavy workloads (writes are slower, reads are fast).
      Low W, high R: Optimized for write-heavy workloads.
      Both high: Strong consistency, but higher latency.
      Both low: High availability, but only eventual consistency.

   Real-world usage
      Cassandra/Dynamo → tunable R, W, N.
      DynamoDB → offers “eventual” (low R+W) vs “strongly consistent” reads (higher R+W).
      Spanner/ZooKeeper/etcd → rely on consensus algorithms (a form of quorum internally).


# Strict quorum vs Sloppy quorum
   https://www.codecalls.com/system-design/high-level-design/sloppy-vs-strict-quorums-in-distributed-systems-a-complete-guide-for-system-design-interviews/
  
# Vector clocks(eventual consistency) for inconsistency resolution  
   What problem do vector clocks solve?
      In a distributed system:
         There is no global clock and one can never even exist, so during network partitions in a AP system writes can be handled by two or more different nodes which can result in different versions of data.
      The key problem:
         How do we know if one event happened before another, or if they are concurrent and how do we decide to move on with the data of which node?
   
   Vector clocks have several important use cases in distributed systems, particularly in scenarios where tracking the order of events and understanding causality is critical. 
   Here are some key use cases:
      Vector clocks are used in distributed databases such as Cassandra or Amazon DynamoDB to settle disputes that arise when several data replicas are updated separately.
      Several people can edit the same document at once using collaborative editing programs like Google Docs.
      In event-driven systems, like distributed logging or monitoring systems, where the sequence of occurrences is important.
      Knowing the sequence in which various nodes operate is crucial for debugging or monitoring distributed systems.
      Several clients may read and edit files simultaneously in distributed file systems such as the Hadoop Distributed File System (HDFS) or Google File System (GFS).
   
   Working and implemntation
      https://www.designgurus.io/course-play/grokking-the-advanced-system-design-interview/doc/vector-clocks-and-conflicting-data

   
   Limitations of Vector Clocks in Distributed Systems
      In an n-node system, the size of a vector clock grows linearly with the number of nodes. 
      Correct implementation challenging, especially in scenarios where nodes are frequently joining as well as leaving the system, and when frequent network partitions are happening.
   
   Why not use global clocks instead of vector clocks?
      Why a global clock sounds appealing (but isn’t)
         If we had a perfect global clock:
            Every write gets a timestamp which means Latest timestamp = latest value.
            Conflict resolution is trivial.
         But this assumes
            Perfect clock synchronization, Zero drift and No network partitions.
            None of these hold in real distributed systems.

# Raft/paxos consensus(Strong consistency)
   Both Paxos and Raft take a very similar approach to distributed consensus, differing only in their approach to leader election. Most notably, Raft only allows servers with up-to-date logs to become leaders, whereas Paxos allows any server to be leader provided it then updates its log to ensure it is up-to-date. 

# Sloppy Quorum and Hinted handoff for handling temporary Node failure
   https://systemdesign.one/hinted-handoff/#fn:8
   Sloppy quorum and hinted handoff are core availability mechanisms in eventually consistent systems, and they do not belong in strongly consistent designs.

   Sloppy quorum
      A sloppy quorum allows a write to be accepted by any W reachable nodes, not necessarily the key’s original replica set, this ensures writes still take place even if no node from replica set is available.

      Normal (strict) quorum behavior
         Assume: N = 3 and W = 2
         Natural replicas for key K: Node B, Node C, Node D

         Normal write (no failures)
         PUT(K, V)
         → B stores V
         → C stores V
         Write succeeds after 2 ACKs.

      Failure scenario (why sloppy quorum is needed)
         Now assume: Node C is temporarily down
         We still want the write to succeed

         If we used strict quorum only:
            Write fails and Availability drops which is unacceptable for AP systems.

      Sloppy quorum in action (step-by-step)
         Current node status
            B → UP
            C → DOWN
            D → UP
            E → UP (not a natural replica)

         Step 1: Client sends write, PUT(K, V)

         Step 2: Router attempts natural replicas
            Send write to B → success | Send write to C → timeout | Send write to D → success
            Now we have ACKs from B and D, so quorum is achieved — write succeeds, this is still a normal quorum (no sloppiness yet).

            Alternate scenario (more failures)
               Now assume both C and D are down, only B is available.

         Step 3: Sloppy quorum kicks in
            Write to B → success
               Router walks the ring clockwise -> Finds Node E (healthy) -> Sends write to E
            Now:
               ACKs from B and E
               Write succeeds even though E is not a natural replica.
            This is sloppy quorum.

      5. What Node E actually stores (important)
         Node E does not pretend to own key K.
         Instead, it stores:
            (K, V, vector_clock)
         Hint: "This write belongs to Node C or D"

   Hinted handoff (what happens later)
      Step 4: Failed node recovers
         Node C comes back online.

      Step 5: Hint replay
         Node E:
            Detects C is alive through gossip protocol.
            Replays stored writes intended for C
            Deletes hint after ACK
            Now replicas are back to: B, C, D
         System converges.

   Read behavior during sloppy quorum
      If a client reads K during this time it might hit:
         B → latest value
         D → stale or missing
         E → latest (temporary)

      If multiple replicas are queried:
         Router compares vector clocks, returns correct version and performs read repair
   
   Why sloppy quorum doesn’t break eventual consistency
      Sloppy quorum changes where data is stored and not how conflicts are resolved.
      Conflict handling still uses:
         Vector clocks | Version comparison | Application-level resolution

# Merkel Tree for detecting consistencies in case of permanent node failures

# Achiving strong and eventual consisteny in a distributed key-value store (can publish article)
   Achieving Strong and Eventual Consistency in Distributed Key-Value Stores
   1. Introduction
      A key-value store is one of the simplest and most widely used data storage systems, mapping a unique key to an associated value. At small scale, building such a system is trivial. However, at large scale—across multiple machines, data centers, and failure domains—the problem becomes fundamentally about consistency, availability, and fault tolerance.
      Two dominant consistency models emerge in distributed key-value stores:
         Strong Consistency
         Eventual Consistency

      This article explains:
         What each model guarantees | How each is implemented | The architectural trade-offs involved | When to choose one over the other

   2. Background: Why Consistency Is Hard
      Distributed systems face three unavoidable realities:
         No global clock, Unreliable networks and Partial failures
      Because of these, replicas can diverge, messages can be delayed, and nodes can fail independently. The CAP theorem formalizes this trade-off:
      A distributed system can guarantee at most two of: Consistency | Availability | Partition tolerance
      Since partition tolerance is mandatory in real systems, the true choice is between:
      CP (strong consistency) | AP (eventual consistency)

   3. Common Foundations (Shared by Both Models)
      Both strong and eventual consistency systems often share these core building blocks:
      3.1 Consistent Hashing
         Keys are mapped to nodes using a hash ring, Adding/removing nodes causes minimal data movement.
      3.2 Virtual Nodes (Vnodes)
         Each physical node owns multiple hash ranges which improves load balancing and simplifies rebalancing.
      3.3 Replication Factor
         Each key is stored on N replicas (e.g., N = 3) which improves durability and fault tolerance.
         Where they differ in how replicas coordinate updates.

   4. Achieving Strong Consistency
      4.1 Definition
         A system is strongly consistent (linearizable) if:
            Every read reflects the most recent successful write
            Operations appear to execute atomically and in a single global order

      4.2 High-Level Architecture
         Strong consistency is typically achieved using leader-based replication.
            Shard (Key Range)
            ├── Leader
            ├── Follower
            └── Follower
         Each shard (or vnode group) has exactly one leader and uses a consensus protocol (Raft or Paxos) for replication.

      4.3 Role of Consensus (Raft)
         Consensus protocols provide:
            Leader election | Log replication | Fault tolerance | Total ordering of operations
         The leader acts as the single source of truth.

      4.4 Write Path (PUT)
         Client sends a write request
            Router hashes the key → identifies the shard
            Request is forwarded to the leader
            Leader: 
               Appends the update to its replicated log -> Sends log entries to followers -> Followers persist entries and acknowledge
         Once a majority quorum acknowledges:
            Entry is committed -> Applied to the key-value store -> Leader responds to the client
         The write is now durable and visible globally.

      4.5 Read Path (GET)
         Simplest approach:
         Reads are served only by the leader
            This guarantees: No stale reads and Linearizability
         More advanced systems may allow follower reads with coordination, but leader reads are the baseline.

      4.6 Failure Handling
         Leader failure → new leader elected
         Follower failure → system continues as long as quorum exists
         Network partition → minority side becomes unavailable and majority side that follows consenus can be available.
         Availability is sacrificed to preserve correctness.

      4.7 Properties of Strong Consistency
         Advantages: No conflicts | Simple programming model | Ideal for critical data
         Disadvantages: Higher latency | Reduced availability during failures | Leader bottleneck

      4.8 Real-World Examples
         etcd, ZooKeeper, CockroachDB, Google Spanner

   5. Achieving Eventual Consistency
      5.1 Definition
         A system is eventually consistent if:
            Replicas may temporarily diverge
            If no new updates occur, all replicas eventually converge.

      5.2 High-Level Architecture
         Eventual consistency uses a leaderless, peer-to-peer model.
         Replica Set
         ├── Node A
         ├── Node B
         └── Node C
         No single coordinator which means any node can accept reads and writes

      5.3 Write Path (PUT)
         Client sends write to any replicaca -> Replica stores the value locally.
         Write is acknowledged after W replicas respond (often W = 1)
         Replica asynchronously propagates updates to others 
         Writes succeed even during partitions.

      5.4 Read Path (GET)
         Client queries R replicas (often R = 1)
         Replica returns its local value
         Value may be stale
         Stronger reads are possible by increasing R.

      5.5 Conflict Detection with Vector Clocks
         Because multiple replicas can accept writes concurrently:
            Each value is tagged with a vector clock
            Vector clocks encode causal history
            They allow detection of concurrent updates
         Example:
            [K → V1, VC = [A:1]]
            [K → V2, VC = [B:1]]
         These updates are concurrent and cannot overwrite each other automatically.

      5.6 Conflict Resolution
         Common strategies:
            Return all versions to the client
            Client merges and writes back
            Last-write-wins (simple but dangerous)
            Application-specific logic
            CRDTs (conflict-free data types)

      5.7 Replica Convergence Mechanisms
         To ensure eventual convergence:
         Read repair: stale replicas updated during reads
         Hinted handoff: temporarily store writes for failed nodes
         Anti-entropy: background synchronization (Merkle trees, gossip)

      5.8 Properties of Eventual Consistency
      Advantages: High availability, Low latency, No leader bottleneck, Scales easily.
      Disadvantages: Stale reads, Conflict resolution complexity, Harder programming model.

      5.9 Real-World Examples
         Amazon Dynamo, Cassandra, Riak, Voldemort.
   
   6. Key Insight
      Strong consistency avoids conflicts by coordination.
      Eventual consistency avoids coordination and resolves conflicts after the fact.
      Understanding this distinction is the foundation of distributed system design.

   9. Conclusion
      Both strong and eventual consistency are valid—and necessary—approaches. Modern distributed systems often support both, allowing engineers to choose the right trade-off per use case.
      A good system designer understands:
         The guarantees each model provideS
         The costs involved
         The business semantics of the data being stored
         That understanding—not memorization of architectures—is what distinguishes strong distributed systems engineers.

# Consistency models
   Consistency models
      Consistency model is other important factor to consider when designing a key-value store. A consistency model defines the degree of data consistency, and a wide spectrum of possible consistency models exist:

      Strong consistency: any read operation returns a value corresponding to the result of the most updated write data item. A client never sees out-of-date data.

      Weak consistency: subsequent read operations may not see the most updated value.

      Eventual consistency: this is a specific form of weak consistency. Given enough time, all updates are propagated, and all replicas are consistent.

      Strong consistency is usually achieved by forcing a replica not to accept new reads/writes until every replica has agreed on current write. This approach is not ideal for highly available systems because it could block new operations. Dynamo and Cassandra adopt eventual consistency, which is our recommended consistency model for our key-value store. From concurrent writes, eventual consistency allows inconsistent values to enter the system and force the client to read the values to reconcile. The next section explains how reconciliation works with versioning.

# Sql vs NoSql
   https://www.tryexponent.com/blog/sql-vs-nosql   

# Design a rate-limitter
   https://bytebytego.com/courses/system-design-interview/design-a-rate-limiter

   More detailed:
      https://www.hellointerview.com/learn/system-design/problem-breakdowns/distributed-rate-limiter

   Why rate limit:
      Prevent servers from being overloaded.
      Prevent resource starvation caused by Denial of Service (DoS) attack.
      Rate limiting is extremely important for companies that use paid third party APIs.
   
   Types of Rate limiter:
      Client-side and Server-side, we can also put a rate limiter on API gateway.

   Functionality:
      When limits are exceeded, the system should reject requests with HTTP 429 and include helpful headers (rate limit remaining, reset time).
      Rate limiting on the basis of user_id, IP address, global counter, request type?
      Error handling and provide messsage to the user.
   Algorithms:
      Token bucket
      Leaky bucket
      Fixed window
      Sliding window logs
      Sliding window counters
   Storing the counter information for rate-limiting
   1. Single-server, in-memory limiter
      Counter storage: in memory (hashmap/dictionary keyed by API key or user ID).
      Example:
         store = { "user123": {tokens: 8, last_ts: 1690000000} }
      Pros: Fastest, zero external dependencies.
      Cons: It doesn’t work across multiple servers (counters are not shared). If you scale horizontally, limits won’t be consistent.
   3. SQL Database
      It can store the counter information with strong consistency but will make the read operations much slower.
   2. Redis
      Centralized state in distributed systems
         Redis provides a shared, consistent store for request counters or tokens.
      Atomic operations
         Rate limiting requires correctness: increments, decrements, token refills must not race.
         Redis supports atomic operations (INCR, DECR, SETNX) and Lua scripting for multi-step logic (e.g., refill + check + consume token in one atomic call), this avoids race conditions across servers.
      Performance
         Redis is in-memory — all data is held in RAM, no disk seeks in the hot path.
         Redis processes commands sequentially on a single thread (per shard), No locks, no context switching, no race conditions.
         Latency is very low: usually sub-millisecond per operation on the same region.
      Expiration (TTL)
         Rate-limiter keys naturally expire (if a user stops calling, we don’t want stale counters).
         Redis supports key expiry, so counters automatically vanish after inactivity, freeing memory.
      Sharding & clustering
         Redis Cluster lets you scale horizontally by distributing keys across nodes.
         Works well with rate limiting because counters are naturally partitioned per key.
      Simplicity
         Compared to using a SQL DB or custom service, Redis has primitives that map directly to rate limiting needs: counters, TTL, atomic updates.

# Design Idempotency handler 
   What is idempotency?
      An operation is idempotent if performing it multiple times has the same effect as performing it once.
   
   Why idempotency matters in distributed systems
      In distributed systems:
         Requests can time out, clients retry, servers may process the request but fail to respond or messages may be delivered more than once(sqs).
      Without idempotency:
         Database comes to an inconsistent state.
      Key rule: Every request that can be retried must be safe to retry.

   Common idempotency patterns
      Idempotency keys (most common)
         How it works
            Client generates a unique idempotency key -> Sends it with the request -> Server stores the key + result
            Now, If the same key appears again → return stored result

         Example (Payments API)
            POST /payments
            Idempotency-Key: 9f8c-1234

         Server-side logic
            if idempotency_key exists:
               return stored_response
            else:
               process request
               store (idempotency_key, response)
               return response

         Storage options
            Redis (TTL-based)
            Database table (strong consistency)
            DynamoDB (conditional writes)

      Natural idempotency via resource design
         Use deterministic resource identifiers.
         Example
            PUT /orders/{order_id}
         Instead of:
            POST /orders
         The same request overwrites the same resource → no duplicates.
         No extra storage
         Not always possible (e.g., payments)

      Database-level idempotency
         Unique constraints
            UNIQUE (order_id)

         If the same insert happens twice:
            First succeeds
            Second fails → treat as success
         Upserts
            INSERT ... ON CONFLICT DO NOTHING
         This is critical for correctness under race conditions.

      Message deduplication (event-driven systems)
         Problem
            Message queues can deliver messages at least once.
         Solutions
            Store message_id in a processed table
            Use Kafka exactly-once semantics (limited cases)
            Deduplicate in consumer logic

         if message_id already processed:
            ack and skip
         else:
            process
            mark processed

   Idempotency vs Exactly-once
      Concept	Reality
      Exactly-once	Hard / expensive / limited
      At-least-once + idempotency	Industry standard
      Golden rule:
         Build idempotent consumers instead of chasing exactly-once delivery.

# Architecture of kafka
   Kafka is a distributed, durable, high-throughput event streaming platform which consists of 7 parts:
      producer,topic,partition,broker,zookeper,consumer
   Why kafka is fast: https://www.youtube.com/watch?v=UNUz1-msbOM&t=3s
   Think of Kafka as a commit log at scale, not a traditional message queue. 
   Kafka uses pull, not push:
      Consumers control their own pace which prevents overload.

   Producer:
      A client or application that produces or sends data into kafka topic.
      A producer creates a record that consist of [Key,Value,Header,Timestamp]. The most important thing to note here is the key, key has a use-case:
         If the producer wants to send data to a specific partition then it is send using key:
            hash(key)%number_of_partitons = x, all messages with same key will be pushed to same partition, this is used where ordering of data is important.
            This might create a hot-spot key
         If no key is provided then default round-robin is used to send message to partition (load-balanced).
      Batching & Buffering
         Producers don’t send every message immediately:
            They batch multiple records per partition.
            Batch size controlled by configs like batch.size and linger.ms(time-based) or buffer.memory.
      Serialization
         Before sending the message producer serializes the data into Byte arrays, this is important because kafka just store bytes.
      Network Transmission
         The producer sends the batched request to the leader broker for that partition.
         Kafka brokers respond with acknowledgments depending on acks setting:
            acks=0: no response needed → fastest but risk of data loss.
            acks=1: leader-only ack → durable on leader, but followers may lag.
            acks=all: waits until all in-sync replicas (ISR) confirm → safest, but slowest.
      Delivery gaurantees
         At-least-once: fastest, message is just pushed, no gaurantee of delivery.
         At-most-once: Message retries until ACK is not recieved, might cause duplicates, consumer resolves duplicates.
         Exactly-once: Uses Idempotent producers and transactions to ensure single delivery, latency is slightly higher.
   
   Broker:
      A broker is a real server that stores data and is responsible to solve read-write requests, a kafka cluster can have 10, 100s or 1000s of brokers depending on the use-case. A broker does the following things:
         Stores partitions of topics, 100s or 1000s of partitions.
         Handle read-write requests.
         Coordinate replication and leader election, done by zookeeper.
      Partition Storage & Replication
         Stores partitions as log segment files on local disk (.log, .index, .timeindex).
         Hosts both leaders and followers for partitions.
         Handles replication between brokers (followers pull data from leaders).
      Consumer Group Coordination
         A broker also acts as group coordinator for some consumer groups.
         Keeps track of active consumers, handles partition assignment, stores offsets in __consumer_offsets.
      Fault Tolerance
         Brokers replicate partitions among each other.
         If one broker dies its partitions’ leaders are re-elected on surviving brokers.
         Note -> A broker cannot have both the leader and follower of the same partition.
      Think of brokers as the execution environment for partitions.
      
      Write request
         Broker Receives the Produce Request
            Request lands on the leader broker for that partition.
            If producer mistakenly sent to a follower, broker returns Not Leader error, and producer retries with correct leader (metadata refresh).
         Broker Appends to Partition Log
            Broker takes the batch and appends it to the active segment file of the partition’s log.
               This is a sequential disk write (very fast).
               Message is assigned the next offset (monotonically increasing).
            OS page cache is used:
               Data written first to OS buffer cache (memory), not immediately flushed to disk.
               Periodic fsync ensures durability.
         Replication to Followers
            Leader sends the new batch to all follower replicas.
            Followers append to their local log.
            Followers send back acknowledgments when caught up.
               If acks=all:
                  Leader waits until all ISR (in-sync replicas) confirm.
               If acks=1:
                  Leader acks as soon as it writes locally (followers may still be catching up).
               If acks=0:
                  Leader doesn’t ack at all (producer just fire-and-forget).
         Broker Sends Response to Producer
            After ack conditions are met, the leader broker sends a Produce Response to producer.
            Response includes:
               Topic, partition, and base offset of written records.
               Error codes if any (e.g., Not Leader, Timeout).
         Failure Scenarios
            Leader failure before ack →
               Producer retries after new leader election.
               If acks=1, data may be lost if leader hasn’t replicated yet.
               If acks=all, data survives (since ISR has it).
            Network timeout →
               Producer retries, If broker already appended, retry may cause duplicate (avoided with idempotence).

      Read request
         Consumer Sends a Fetch Request
            Consumer asks for data from specific topic-partition starting at a given offset.
            Request looks like:
               topic & partition
               fetch_offset (where to start)
               max_bytes (how much data to fetch)
               max_wait_time (wait before responding if no data immediately available)
            This allows long polling: the broker can wait until new records arrive instead of returning empty responses.
         Broker receives the request and identifies the log segment file containing the requested offset.
            It uses:
               Offset index (offset → byte position in segment file).
               Time index (timestamp → offset, for time-based queries).
            This avoids scanning the whole file.
         Reading Data from Log
            Broker reads the batch of messages from the segment file.
            Since logs are append-only, this is a sequential read → very fast.
            The real trick: OS Page Cache and zero copy:
               Page Cache
                  Normally, applications manage their own memory (read/write to disk using buffers).
                  Kafka instead relies on the Operating System’s Page Cache, the OS keeps recently read or written disk pages in memory (RAM).
                  When Kafka writes a message:
                     It’s appended sequentially to a log file on disk, the OS then automatically caches those disk pages in memory.
                     So if consumers quickly read the data, Kafka can serve it directly from RAM without hitting disk again.
               Zero-Copy
                  In traditional I/O, when sending data from disk to a client over the network:
                     Data is copied from disk → kernel buffer.
                     Copied again to user space (application buffer).
                     Copied back into kernel space (socket buffer) and finally sent over the network.
                  That’s 3–4 memory copies per message, which wastes CPU and RAM bandwidth.
                  Kafka avoids this using the sendfile system call (zero-copy).
                     Data goes directly from disk → kernel buffer → network socket, skipping user-space copies.
                     The Kafka broker never actually touches the message payload in memory.
         Optimizations in Read Path
            Long Polling
               Prevents consumers from busy-polling.
               Consumer waits until new data arrives or timeout hits.
            Batching
               Broker returns batches of records instead of single messages which reduces network round-trips.
            Compression Handling
               Messages are stored compressed.
                Broker may return compressed batches → consumer decompresses which saves broker CPU.

      Partition
         The real unit of storage and parallelism in Kafka is the partition.
         Features:
            A partition is an append-only commit log.
            Records are written sequentially and assigned a monotonic offset.
            Offsets are immutable and ordered.
            Each topic has 1+ partitions, distributed across brokers.
         Why Partitions?
            Scalability
               More partitions = more parallelism for producers/consumers.
               Each partition is a separate log file → can be placed on different brokers.
            Fault Tolerance
               Each partition can have replicas (leader + followers).
            Ordering Guarantees
               Ordering is guaranteed within a partition, but not across partitions.
         Partition Internals (On Broker)
            Each partition consists of segment files on disk:
            Log Segment (.log) → actual messages.
            Index File (.index) → offset → byte position.
            Time Index (.timeindex) → timestamp → offset.
            Example:
               00000000000000000000.log        # first segment
               00000000000000000000.index
               00000000000000000000.timeindex

               00000000000001000000.log        # next segment
               00000000000001000000.index
               00000000000001000000.timeindex
            Writing to a Segment
               New records are always appended to the active segment (latest one).
               Once a segment reaches a threshold (default ~1 GB), it’s rolled over and a new segment is created and the old segment becomes immutable (read-only).
               Sequential appends = very fast (disk-friendly).
            Index Files
               Offset Index (.index)
                  Sparse index (doesn’t store every offset).
                  Example: every 4 KB, it stores offset → position.
               Broker uses this to jump near the record, then scans forward in .log.   
               Time Index (.timeindex)
                  Maps timestamp → offset.
                  Used for queries like “give me messages after 2023-09-01 12:00:00.”
            Log Cleanup Policies
               Kafka manages old log segments via two policies:
               Delete (Retention Policy)
                  Segments older than log.retention.hours OR larger than log.retention.bytes are deleted.
                  Example: keep data for 7 days.
               Compaction
                  For topics with cleanup.policy=compact.
                  Keeps only the latest record per key across segments.
                  Example: user profile updates (latest name overrides old).
                  Compaction runs in the background using a log cleaner thread
            OS Page Cache Optimization
               Log files are memory-mapped into OS page cache.
               If data is hot → served from memory (very fast).
               If cold → sequential disk read (still efficient).
         Partition Assignment
            Each partition has one leader and multiple followers.
            Leader handles all reads/writes and followers replicate from the leader.
         Partition and Consumer Parallelism
            Kafka assigns one partition to exactly one consumer in a consumer group.
            If topic has 6 partitions and group has 3 consumers → each consumer gets 2 partitions.
            If consumers > partitions → some consumers stay idle.
            If partitions > consumers → consumers handle multiple partitions.
         Retention & Compaction in Partitions
            Retention: Old segments are deleted after X days or size threshold.
            Log Compaction: Instead of deleting, keep only the latest record for each key.
            Example: user profile updates (only the latest value matters).
         Visualization
            Topic: "orders" (6 partitions, replication factor=3)
            Partition 0 -> Leader: Broker1 | Followers: Broker2, Broker3
            Partition 1 -> Leader: Broker2 | Followers: Broker1, Broker3
            Partition 2 -> Leader: Broker3 | Followers: Broker1, Broker2
            Partition 3 -> Leader: Broker1 | Followers: Broker2, Broker3
            Partition 4 -> Leader: Broker2 | Followers: Broker1, Broker3
            Partition 5 -> Leader: Broker3 | Followers: Broker1, Broker2

            Consumers in a group:
               Consumer A → Partitions 0, 3
               Consumer B → Partitions 1, 4
               Consumer C → Partitions 2, 5

      Topic:
         A topic is a named logical category/feed to which records are published by producers and from which consumers read.
         Think of it like a folder in a filesystem, where partitions are the files inside that folder.
         Topic: user_events
            ├── Partition 0
            ├── Partition 1
            ├── Partition 2
         Why Topics?
            Provide logical separation of data streams.
            Topics are identified by a string name (e.g., "orders", "click_stream").
            Usually grouped by business domain or event type.
         Retention and Compaction
            Topics control how long messages live:
               Retention (delete policy)
                  Messages kept for X time (e.g., 7 days) or until log exceeds size limit.
                  After that, old segments deleted.
               Compaction policy
                  Kafka keeps only the latest record per key.
                  Useful for changelog topics (e.g., latest user profile).
            A topic can be configured as:
               delete (default), compact, delete + compact (hybrid)
         Topics vs Queues
            Traditional queue → message is deleted once consumed.
            Kafka topic → message stays until retention expires, regardless of consumption.
            Multiple consumers (groups) can independently read the same topic at their own pace.
      
      Consumer:
         Consumer Startup
            When a consumer starts, it must know which topic(s) it subscribes to.
            Be part of a consumer group (via group.id).
            Connect to a Kafka broker (called the group coordinator) that manages its group.
         Partition Assignment
            Consumer joins its group by sending a JoinGroup request to the coordinator.
            Coordinator assigns specific partitions of subscribed topics to each consumer.
            Partition assignment strategy can be:
               Range (default), RoundRobin, Sticky (minimize partition movement during rebalances).
            Example:
               Topic cricket_events has 6 partitions and consumer group cricket_group has 3 members.
               Assignment:
                  Consumer A → partitions 0,1
                  Consumer B → partitions 2,3
                  Consumer C → partitions 4,5
         Fetching Records (Read Request)
            Once partitions are assigned:
               Consumer sends a FetchRequest → {Topic: cricket_events, Partition: 2, Offset: 1000, Max bytes to fetch}
               Broker looks up the .index file, finds the right .log segment, reads sequentially.
               Broker responds with a FetchResponse containing a batch of records.
               Consumer reads in batches, not single messages (better throughput).
            What is an Offset?
               Each partition in Kafka is an ordered log.
               Every message in the log has a unique number called an offset.
               Example:
                  Partition 0 (cricket_events):
                     Offset 0 → {"match_id": 101, "event": "toss"}
                     Offset 1 → {"match_id": 101, "event": "run_scored", "runs": 4}
                     Offset 2 → {"match_id": 101, "event": "wicket_taken"}
               Offset = "where in the log the consumer is".
            How Does Consumer Know Initial Offset?
               When a consumer first subscribes to a topic, Kafka has to decide from which offset to start.
               This is controlled by:
                  auto.offset.reset setting:
                     earliest → start from beginning of the partition.
                     latest → start from the end (only new messages).
                     none → throw error if no offset is committed.
                  If the consumer has run before, Kafka checks __consumer_offsets (the internal topic).
                     If an offset was previously committed → resume from there.
                     If not committed → fall back to auto.offset.reset.
            Reading Data (Fetch Cycle)
               Once assigned a partition consumer sends FetchRequest to broker:
                  "Give me records from offset X".
                  Broker returns a batch of records starting from that offset and consumer processes the records one by one (or batch-wise).

            Processing → Tracking → Committing Offsets
               This is the heart of it. Let’s say Consumer A has Partition 0:
                  Example flow:
                     Last committed offset = 100.
                     Consumer asks broker: "give me messages from 101".
                     Broker sends offsets 101 → 110.
                     Consumer processes them.
                  Now what? The consumer must track progress:
                     The consumer maintains an in-memory pointer to "last processed offset" (e.g., 110).
                     At commit time → it writes 111 (next offset to read) into __consumer_offsets.
               Why 111, not 110?, because commits are “the next message to read”, not “the last message processed”.

            Committing Offsets (2 Modes)
               Auto commit (enable.auto.commit=true)
                  Kafka client auto commits every interval (default 5s).
                  Risk: If crash happens in between → some processed messages not committed → duplicates on restart.
               Manual commit (preferred in real-world)
                  App commits offsets only after successful processing (e.g., after writing to DB).
                  Ensures no lost messages, but duplicates possible (at-least-once).
         Deserialization
            Messages come as raw byte arrays.
            Consumer applies deserializer (e.g., JSON, Avro, Protobuf).
            
       __consumer_offsets?
         An internal Kafka topic created automatically by the cluster that stores committed offsets for every consumer group and partition.
         Compacted topic: Old offset records for the same key are removed → only the latest is kept.
         Without this, Kafka wouldn’t know where a consumer left off after a restart.
         Topic Structure
            Default: 50 partitions (configurable via offsets.topic.num.partitions).
            Replication factor usually = 3 (offsets.topic.replication.factor).
            Each partition stores offsets for many consumer groups.
         Message Format in __consumer_offsets
            Each record (key-value pair) represents an offset commit:
               Key: (group, topic, partition)
               Value: { committed_offset, metadata, commit_timestamp, expire_timestamp }
            Example:
               Key   = (cricket_group, cricket_events, partition-2)
               Value = { offset=1050, metadata="processed till 1050", ts=2025-09-16T12:34:00Z }

   Delivery Semantics
      At-most-once
         Commit offset before processing
         Possible data loss
      At-least-once (default)
         Process → commit
         Possible duplicates
      Exactly-once
         Achieved via:
            Idempotent producers
            Transactions
            Atomic offset commits
         Used in:
            Kafka Streams
            Financial systems
   
   Kafka Streams & Connect (Brief)
      Kafka Streams
         Stateful stream processing
         Uses local RocksDB
         Exactly-once guarantees
      Kafka Connect
         Source & Sink connectors
         Example:
         MySQL → Kafka
         Kafka → Elasticsearch

# Design a messaging queue
   Requirments
      -> Asynchronous processing between sevices, handle high spikes, avoid tight coupling.
      -> P2P(message processed by one consumer) or Pub/Sub(message processed by multiple consumers).
      -> Message delivery (at-least-once,at-most-once,exactly-once).
      -> Messages in order or not.
      -> Fault tolerance(Replication of data).
      -> Persistent or Transient messageing.
      -> Dead-letter-queue for fault tolerance.
   https://www.designgurus.io/answers/detail/how-to-design-a-message-queue-for-system-design-interviews
   http://confluent.io/learn/kafka-dead-letter-queue/#conclusion
   https://www.systemdesignhandbook.com/guides/message-queue-system-design/

# Load balancing algorithms
   Network layer LB
      Static Algorithms
         Round robin
            Each server gets request one by one as they arrive
            Advantages & Disadvantages:
               Equal distribution of requests.
               Server with High capacity won't be able to utilise it's resources optimally.
         Weighted Round robin
            Each server gets request assigned to their weight, weight is generally directly proportional to the capacity and speed at which a server can work, some servers have high some low.
            server1 with capacity 3 gets first 3 requests and 4th and 5th request goes to server2 with weight 2.
            Advantages & Disadvantages:
               Distributes load according to server capacity.
               Still assumes requests are similar in complexity, what if heavy requests still gets to one server and overburden it.         
         IP hash
            Uses a hash function (client IP, session ID, or request attribute) to pick a server. Same client → same server.
            Sticky sessions, eg -> Web apps where session data is stored locally on a server (e.g., shopping carts, authentication).
            As long as the server pool remains unchanged, the client always routes to the same server.
            Advantages & Disadvantages:
               Provides session persistence without extra state storage.
               Multiple clients sitting behind a proxy server will get served by same server, which might overburden that server.
               IP hash may cause unequal load distribution among servers. 
               Fails if a server goes down (sessions lost unless replicated), consisten hashing is needed.
      Dynamic Algorithms
         Least Connections:
            Routes new request to the server with least active connection.
            Systems with long-lived connections (e.g., video streaming, chat apps, WebSockets).
            Advantages & Disadvantages:
               Provides balancing with servers with equal capacity.
               Prevents one server from being overloaded with sticky sessions.
               TCP connection can be active but serves no requests so it becomes useless.
               Requires real-time monitoring of all active connections.
               Ignores request "weight" – A server may have fewer connections but each is resource-heavy (e.g., video transcoding).                  
            Real-World Example
                  Imagine a video conferencing platform:
                     Some users just join as listeners (low load).
                     Others share video streams (high load).
                     If we used Round Robin, one server could get unlucky and end up with all video-heavy connections.
                     With Least Connections, new participants are pushed toward servers that are handling fewer active sessions → smoother experience.
                     
         Weighted Least Connections (WLC)
            Similar to Least Connections, but each server has a weight that reflects its relative capacity (CPU, RAM, bandwidth).
            The load balancer routes requests to the server with the fewest active connections per weight unit Score = Active Connections / Weight.
            Advantages & Disadvantages:
               Makes best utilization of servers with high capacity and prevents weaker from getting overburden.
               Assumes all connections consume similar resources, but that's not the case everytime.

         Least Response Time Algorithm
            This algorithm routes traffic to the server with the lowest average response time and the fewest active connections.
            It’s basically a smarter extension of Least Connections, where not just connection counts but also real performance (latency) is factored in.
            Load balancer periodically checks:
               Average response time (e.g., ping, HTTP health check, monitoring metrics), active connection count for each server.
               It calculates a "score" (fast + less loaded = better) and the next request goes to the server with the best score.
            Advantages & Disadvantages:
               Directs traffic to the most responsive server.
               Accounts for both server load (connections) and network latency.
               Requires continuous monitoring and response-time measurement.
            Real-World Example
               Think of Netflix or Cloudflare CDN:
                  A user in Germany should connect to the nearest, fastest edge server (say, Frankfurt).
                  If Frankfurt is overloaded, the system sends them to Amsterdam (slightly further, but faster than a congested Frankfurt).
                  This ensures global users always experience minimal latency.
   https://www.designgurus.io/answers/detail/what-are-different-load-balancer-algorithms

# Architecture of Redis(Remote dictionary service)
   Redis is an in-memory data store commonly used as a cache, key–value database, and message broker in large-scale systems.
   To provide durability, high availability (HA), and scalability beyond a single server, various deployment architectures are used, including Standalone, Leader-Follower Replication, Redis Sentinel, and Redis Cluster. 
   The architecture of Redis is fundamentally an in-memory(RAM), single-threaded data structure server that stores data in RAM for high performance. 

   1. Core Design Philosophy
      At a high level, Redis is fast because it embraces three principles:
         In-memory first
         Single-threaded execution model (for command processing)
         Efficient data structures + minimal abstraction layers
      Every architectural decision flows from these.

   2. In-Memory Storage (The Biggest Win)
      Why memory matters
         RAM access: ~100 ns
         SSD access: ~100 µs
         HDD access: ~10 ms
         Redis keeps the entire working dataset in RAM, eliminating disk I/O from the critical path.

      Implications
         Reads and writes are just pointer dereferences and CPU cache-friendly operations
         No buffer pool, no page faults, no disk seek latency
         Predictable latency (p99 stays low)
         Disk is only used for durability, never for serving reads.

   3. Single-Threaded Command Execution
      This is one of Redis’s most misunderstood features.
      What “single-threaded” actually means
         One thread executes all client commands
         No locks, no mutexes, no contention
         I/O is handled asynchronously (more on that later)

      Why this is fast
         In multi-threaded systems:
            Locks → cache invalidation → context switches
            Contention increases non-linearly under load
         Redis avoids all of this:
            Commands execute sequentially
            Each command is atomic by design
            CPU spends time doing useful work, not synchronization

      Trade-off
         One core per Redis instance for command execution
         Solution: scale horizontally (sharding, clustering)
         Redis trades vertical CPU scalability for predictable low latency.

   4. Event-Driven Architecture (Reactor Pattern)
      Redis uses an event loop based on epoll (Linux), kqueue (BSD/macOS), or select.
      Components
         Event loop
         Non-blocking sockets
         State machine per connection

      Flow
         Clients send commands over TCP -> Socket becomes readable -> Event loop picks it up -> Command parsed and executed immediately -> Response written back asynchronously.
         Why this is fast
            No thread-per-connection overhead
            One thread can handle tens of thousands of connections
            Zero context switching


   5. Extremely Optimized Data Structures
      Redis does not use generic data structures.
      It implements custom, cache-friendly, specialized structures tailored for each data type.
   
   6. Persistence Is Off the Critical Path
      Redis persistence is asynchronous.
         RDB (Snapshotting) -> Forks the process -> Child writes snapshot to disk -> Parent continues serving requests

         AOF (Append Only File)
            Commands appended sequentially
            Can be fsync’ed:
               every write
               every second (most common)
               never
      Why this is fast
         Writes don’t block reads
         Sequential disk I/O only
         Fork uses copy-on-write (cheap if memory changes slowly)
   
   Common use cases in system design:
      Cachin, Key-value store, Rate limitting, Session storage, Pub/Sub messaging.
   
   When Redis is not fast and ideal when:
      Dataset doesn’t fit in memory | Heavy CPU-bound operations | Complex querying needed | Strong consistency across nodes required
   
   What Is I/O Multiplexing (Conceptually)
      I/O multiplexing = monitoring many file descriptors at once and reacting only when they are ready
      Instead of: “Wait on this socket”
      Redis says: “Tell me which sockets are ready, and I’ll handle them”
      Key insight
         Redis never blocks waiting for data. It only reads when the OS guarantees data is available.

      OS Primitives Redis Uses
         Redis doesn’t invent this — it uses OS facilities:
            OS	            Mechanism
            Linux	         epoll
            macOS / BSD	   kqueue
            Older systems	select / poll
         Redis wraps these in an abstraction called ae (asynchronous events).
      
      epoll (Linux) – The Key Mechanism
         Core epoll calls
            epoll_create()
            epoll_ctl()
            epoll_wait()

         What epoll does
            Kernel tracks thousands of sockets it knows which sockets are currently readable or writable.
            Redis asks: 
               epoll_wait(epfd, events, ...)
            Kernel returns only ready sockets
            Critical property
               O(1) readiness notification | No scanning all FDs
      
      Redis Event Loop Architecture
         Redis’s event loop is built around I/O multiplexing.
         while (server_running) {
            processFileEvents();   // I/O multiplexing
            processTimeEvents();   // timers, expiration, etc.
         }

      File Events in Redis (The Heart of It)
         Each socket is a file descriptor (FD).
         Redis registers:
            READ events, WRITE events
         Example
            Client socket fd=17
            → registered for AE_READABLE
         Kernel notifies Redis when:
            New data arrives and Output buffer can accept more data
   
   Mental Model Summary
      Redis is fast because it turns every request into:
         Socket read → function call → memory access → socket write   
      https://www.youtube.com/watch?v=5TRFpFBccQM


# What is Proxy Server
   https://www.designgurus.io/course-play/grokking-system-design-fundamentals/doc/what-is-a-proxy-server

# Caching and Distributed caching
   Types of caching
      Client-side caching (e.g., browser caches images, CSS, JS).
      CDN caching (edge servers caching static content close to users).
      Application-level caching (in-memory caching, like using Redis or Memcached).
      Database caching (query results or indexes cached for faster lookups).
      OS-level caching (page cache, disk cache, etc.).
   Choosing the Right Strategy
      https://codeahoy.com/2017/08/11/caching-strategies-and-how-to-choose-the-right-one/
      Read-heavy, infrequent writes → Cache-aside or Read-through.
      Consistency-critical data → Write-through.
      High write throughput, eventual consistency acceptable → Write-back.
      Write-heavy, low read probability → Write-around.
   Quick mental model:
      Cache-aside = app manages cache, best for flexibility.
      Read-through = cache manages itself, simpler for the app.
      Write-through = cache + DB always in sync, safer but slower.
      Write-back = fastest writes, but risky.
      Write-around = don’t waste cache space on writes that may never be read.

# Transaction handling in distributed systems
   Generally ACID properties are always followed while carrying on a transaction, but a transaction itself is limited to the database it is working on, so in case of distributed system (A and B), the transaction performed in A is independent of B which will result in an inconsitent state if any of the transaction fails.
   Here we need to think of something above then ACID properties, we have 3 approaches that are used in system design we will define each one by one.
   2-Phase commit (Synchronous, Strong consistency):
      Phase 1: Prepare (Voting Phase)
         The Coordinator sends a PREPARE message to all participants:
            “Can you commit this transaction?”
         Each participant:
            Executes the transaction up to the point of commit.
            Writes all necessary data and locks the resources.
            Logs a “ready to commit” record to stable storage (so it can recover if it crashes).
         Replies:
            VOTE_COMMIT if ready, or
            VOTE_ABORT if something went wrong.
         If any participant votes abort, the coordinator will abort the entire transaction.
      Phase 2: Commit (Decision Phase)
         If all participants vote commit:
            Coordinator logs GLOBAL_COMMIT and sends COMMIT to all participants.
         Participants then:
            Commit their local transactions.
            Release locks and confirm back to the coordinator.
         If any participant voted abort or didn’t respond in time:
            Coordinator logs GLOBAL_ABORT and sends ABORT to everyone.
            Participants roll back their local transactions.
      Limitations
         Blocking Problem
            If the coordinator crashes after participants vote COMMIT but before they receive the final decision → they must hold locks indefinitely, waiting to hear the result.
            This can block the system, reducing availability.
         Coordinator Single Point of Failure
            2PC assumes the coordinator’s log is durable.
            Recovery requires accessing this log — if it’s lost, participants can’t decide safely.
         Performance
            Two network round trips per transaction (prepare + commit).
            Participants hold locks longer, reducing concurrency.
   
   Saga pattern (Asynchronous, Eventual Consistency):
      Explained above

# Distributed concurrency control
   https://notebook.zohopublic.in/public/notes/u3i1s8441ef17edee467bb020cc6974b3d7f9
   Concurrency refers to multiple operations being executed overlapping in time.
   In a distributed system, this happens across multiple machines (nodes), each possibly handling its own threads or processes.
   For example:
      Multiple users updating the same record in a distributed database.
      Multiple microservices handling events that depend on shared resources.
      Parallel processing of data shards in a distributed computation.
   
   There are two main concurrency control mechanisms:
      Pessimistic	concurrency control(PCC):
         Prevent conflicts by blocking concurrent access.	
         Examples -> Locks, Two-Phase Locking (2PL), Distributed Locks
      Optimistic concurrecncy control(OCC)	
         Allow concurrent operations, detect and resolve conflicts later.	
         Examples -> OCC (Optimistic Concurrency Control), MVCC (Multi-Version Concurrency Control)
   
   PCC:
      Pessimistic Concurrency Control assumes that conflicts between concurrent transactions are likely to happen, so it prevents them from happening in the first place by locking data before access. It’s called “pessimistic” because it assumes the worst-case scenario — that another transaction might interfere.
      Philosophy:
         “Before I read or write something, I’ll make sure nobody else can touch it.”
      
      How PCC Works — Step by Step
         A transaction under PCC goes through these phases:
         1. Lock Acquisition:
               Before reading or writing an item, the transaction requests a lock. Shared Lock(for reading) or Exclusive Lock(for writing).
               Shared Lock:
                  Multiple users can read but no one can write at that time which means no one take an exclusive lock when any one has accquired a shared lock.
               Exclusive Lock:
                  Accquired for writing and no other user can read/write at that time.
         2. Data Access:
               Once a lock is acquired, the transaction reads or writes safely — no other transaction can violate the isolation.
         3. Commit or Rollback:
               On commit → locks are released, and changes are made permanent.
               On rollback → changes are undone, and locks are released.
               
      Locking Protocols in PCC
         The most common protocol enforcing PCC is Two-Phase Locking (2PL).
         The core rule: A transaction cannot obtain any new locks after it releases any lock. 
         Two-Phase Locking (2PL)
            Growing phase: The transaction acquires all needed locks (but doesn’t release any).
            Shrinking phase: Once it releases a lock, it can’t acquire new ones.
            Ensures serializability — the gold standard of isolation.

      Advantages
         Best for high-value, high-integrity systems (banking systems).
         It is strong and serializable

      Disadvantages
         Deadlocks are possible.
         Slower then OCC under low contention.

      Deadlock Handling Techniques
         Detection: Build a wait-for graph and detect cycles (Oracle, SQL Server).
         Timeouts: Abort any transaction waiting too long (MySQL).
         Prevention: Enforce global ordering or use timestamp-based schemes (e.g., wait-die, wound-wait).
   
   OCC:
      Optimistic Concurrency Control assumes that conflicts between concurrent transactions are rare, so it allows them to proceed without locking, and checks for conflicts only at commit time.  It’s called "optimistic" because it bets that most transactions will not interfere with each other.
      The philosophy:
         “Let everyone work in parallel — we’ll sort out conflicts at the end.”
       
      OCC Workflow: The 3 Phases
         OCC typically runs each transaction through three distinct phases:
         1. Read Phase
            The transaction:
               Reads data items (and their versions or timestamps).
               Performs computations locally, without acquiring locks.
               Buffers all intended writes in a private workspace.
            No changes are made visible yet.

         2. Validation Phase
            Just before committing:
               The system checks whether any of the data read by this transaction has been modified by another committed transaction since it started.
               This is done by comparing version numbers, timestamps, or commit sequences.
            If validation passes → proceed to commit.
            If validation fails → abort and retry.

         3️. Write Phase
            If validation succeeds:
               Writes are applied to the database atomically.
               The transaction is now visible to others.

      OCC Implementation Details
         There are a few ways OCC is implemented, depending on the system:
         Timestamp-based:                  
            Working -> Each transaction has start and commit timestamps. Validation ensures no write conflicts between overlapping transactions.	
            Example -> Google Spanner, CockroachDB
         Version-based (Compare-and-Set):
            Working -> Each record has a version number. During commit, if the version changed, the transaction aborts.	Example Example -> DynamoDB, MongoDB, Redis
         Conflict detection via write-sets:	
            Working -> Compare the transaction’s read/write sets with others.	
            Example -> Optimistic STM (software transactional memory)
      
      Advantages
         Non-blocking: No locks → high concurrency and low latency for reads.
         Deadlock-free:	Since there are no locks, circular waits can’t occur.
         High throughput under low contention:	Ideal for systems with mostly independent operations.
         Simplicity: Easier to reason about compared to distributed locks.
      
      Disadvantages
         High abort rate under contention: When multiple transactions frequently update the same data, many will fail validation.
         Waste of compute: Failed transactions still consume CPU and memory.
         Validation overhead: Requires careful tracking of read and write sets.
         Not ideal for long-running transactions: The longer a transaction runs, the higher the chance its data becomes stale.

   Which should be used when:
      Scenario	Type	      Recommended                                  Control	   Reason
      Movie Booking	      High contention, low tolerance for conflict	PCC	      Prevent double-booking
      Flight Booking	      High contention, multi-entity atomicity	   PCC	      Ensure global consistency
      E-commerce	         Mixed workloads, cart + checkout	            OCC + PCC	Balance scalability & correctness
      Banking	            Critical consistency 	                     PCC	      Absolute correctness required
      Blog / CMS	         Read-heavy, low contention	                  OCC	      Scalable and simple
      Streaming Platform	Read-dominant, per-user writes	            OCC	      Minimal contention, better throughput

   Rule of Thumb
      Conflicts are rare, but reads/writes are frequent -> OCC
      Conflicts are frequent, and correctness is critical -> PCC
      You have read-heavy workloads	-> OCC / MVCC
      You have write-heavy or high-contention workloads -> PCC
      You can tolerate retries -> OCC
      You can’t afford retries or rollbacks -> PCC

   Deadlocks can occur in PCC but not in OCC:
      Let's take an example of bank transfer between two accounts A = 100 and B = 100;
         Transaction T1 -> debit A by 50 and credit B by 50
         Transaction T2 -> debit B by 20 and credit A by 20
         PCC:
            time t1 -> T1 takes shared lock on Account A (for withdrawal) for reading.
            time t2 -> T2 rakes shared Lock Account B (for withdrawal) for reading.
            timr t3 -> T1 tries to take exclusive lock on Account B → waits (T2 has it)	
            time t4 -> T2 tries to take eclusive lock Account A → waits (T1 has it)
            Now:
               T1 waits for T2 to release B.
               T2 waits for T1 to release A.
            Neither can proceed and this results in a deadlock. Eventually, the database’s deadlock detector aborts one of them to resolve it.
         
         OCC:
            time t1 -> T1 reads A, T2 reads B
            time t2 -> T1 writes on B and T2 writes on A, but none of them commits.
            time t2 -> before commiting both check if value of B in T1 and A in T2 has been changed.
            time t3 -> if yes then retry or retries, if no then both commit.
            Now, possible outcomes:
               If T1 commits first, it updates A and B (new A=50, B=150).
               When T2 validates, it sees that A and B have changed → validation fails.
               T2 aborts and retries.
            No one ever waits for a lock, No circular dependency, No deadlock possible — one transaction simply fails validation and retries.
   
   Both OCC and PCC provides strong consistenct but OCC can be configured for eventual consistency.

# 2 Phase-Locking in PCC
    There are 3 types of 2-PL:
      Potential issues
         Deadlocks: 2PL can lead to deadlocks, where two or more transactions are waiting for each other to release a lock. 
         Cascading rollbacks: In some implementations, if a transaction aborts, it may cause other transactions that have already 

      Conservative 2 PL:
         Conservative 2PL is a variation of the Two-Phase Locking protocol designed to prevent deadlocks entirely. It is also known as the Static-2PL. The key feature of Conservative 2PL is that a transaction acquires all the locks it needs at the very beginning of the transaction before it starts executing. If the transaction cannot acquire all the required locks, it does not proceed and waits until all locks become available.
         committed to abort as well, a situation known as cascading rollback. 
         Advantages:
            Deadlock-free
            Simple correctness	Transactions either run with full lock set or not at all.
         Disadvantages:
            Low concurrency.
            High waiting time before execution, must wait for all resources to be free.
            Impractical for dynamic transactions, many real transactions don’t know what they’ll need upfront.

      Rigorous 2 PL:
         Rigorous 2PL is the strongest and most conservative form of Two-Phase Locking (2PL).
         All locks (both shared and exclusive) are held by a transaction until it either commits or aborts.
         So:
            No lock is released before the transaction ends.
            All locks are acquired in the growing phase.
            Once the transaction commits → all locks are released together.
         Advantages:
            Equivalent to transactions running one-by-one in real-time order.
            No dirty reads
         Disadvantages:
            Even readers must wait for writers (and vice versa).
            Circular waits can still form (same as Strict 2PL).
            Locks held until commit can block other queries.

      Strict 2 PL:
         Core Rule:
            In Strict 2PL, a transaction holds all exclusive (write) locks until it commits or aborts.
         So:
            Exclusive Locks are acquired during the transaction and they are released only after commit/abort — never earlier.
            This prevents other transactions from seeing uncommitted (dirty) data, if a transaction is updating data then another transaction will never be able accquire shared lock on it.
         Advantages:
            No dirty reads 
            No cascading rollbacks
            Guarantees strict serializability (stronger than plain serializability)
         Diadvantages:
            Deadlocks are still possible
            Low concurrency, Long transactions block others from accessing the same rows because of exclusive locks.
         Deadlock Handling in Strict 2PL
            Wait-for graph detection:
               A graph is created where a node t1->t2 implies that t1 transaction is dependent on some resource locked by t2.
                  Example:
                     Suppose t1->t2->t2 and t3->t1, this detects a cycle which means there is a deadlock. 
                  To prevent this any one of the transaction is discarded based on several factors like:
                     longest running transactions, transaction about to complete, updates done by a transaction.
            Lock timeouts (MySQL)
            Timestamp-based prevention (e.g., wound-wait, wait-die)

      Comparison With Other 2PL Variants
         Feature	            Basic 2PL	         Strict 2PL	         Rigorous 2PL	         Conservative 2PL
         Lock acquisition	   Dynamic	            Dynamic	            Dynamic	               All at start
         Lock release	      After growing phase	At commit (X locks)	At commit (all locks)	At commit (all locks)
         Deadlocks	         Possible	            Possible	            Possible	               Avoided
         Dirty reads	         Possible	            Prevented	         Prevented	            Prevented
         Cascading rollbacks	Possible	            Prevented	         Prevented	            Prevented
         Concurrency	         High	               Medium	            Low	                  Lowest (often)
         Used in	            Theory	            Most DBs	            Serial isolation	      Specialized cases

# SQS vs SNS, when to use which and SQS+SNS combined
   Core Difference in Philosophy
      Concept	         SNS	                              SQS
      Type	            Publish/Subscribe (Push)	         Queue (Pull)
      Message Storage	No (ephemeral)	                     Yes (persistent)
      Delivery Model	   Push to all subscribers immediately	Stored until consumed
      Consumer Pattern	Many consumers get same message  	One consumer processes message
      Reliability Focus	Notification delivery	            Guaranteed processing

   SNS is like a loudspeaker — it shouts messages to everyone listening.
   SQS is like a mailbox — it holds your message safely until someone picks it up.

   Asynchronous Processing:
      When you say “asynchronous processing”, you typically mean:
         Producer sends work and moves on.
         Consumer picks it up eventually (not immediately).
         You want guaranteed delivery, retries, and durability.
      SNS limitation:
         SNS does not persist messages. It only tries to deliver them to subscribers immediately.
         If the subscriber (say, your HTTP endpoint or Lambda) is unavailable or slow, the message might be lost or eventually dropped after retries.
      SQS advantage:
         SQS stores messages durably in the queue (for up to 14 days).
         Consumers can fetch and process them whenever they’re ready, even hours later.
         If a consumer crashes mid-processing, the message returns to the queue for retry.
      
   One Producer → One Consumer (Point-to-Point) Model
      In point-to-point communication:
         Each message should be processed by exactly one consumer.
         You don’t want multiple services handling the same job.
      SNS limitation:
         SNS delivers messages to all subscribers.
         So if you have multiple subscribers, all of them receive the message — it’s inherently one-to-many.
      SQS advantage:
         In SQS, once a message is consumed and deleted by one worker, it’s gone. So only one consumer processes it.
         Even if you have multiple worker instances, each message is given to exactly one of them (load balanced by the queue).

   Background Jobs Need Persistence and Retries
      Background tasks — like:
         Generating reports, Processing uploads, Sending emails in batch all need to be durable and retryable.
      SNS limitation:
         SNS doesn’t keep messages for later. If your background job service is down or temporarily unavailable, messages are lost after a few retries.
      SQS advantage:
         SQS guarantees message persistence and visibility timeouts.
         If a worker fails mid-task, the message becomes visible again for another worker.
         You can even use dead-letter queues (DLQs) for failed messages.
   
   Combined Power: SNS + SQS
      What if you want both:
         Fan-out to multiple systems (like SNS)
         Reliable, decoupled, asynchronous processing (like SQS)
      Use them together:
         Producer → SNS Topic
            -> SQS Queue A (Service A)
            -> SQS Queue B (Service B)
            -> Lambda/Email (notification)
      Each SQS queue receives a persistent copy of the message from SNS, and each consumer processes it asynchronously and reliably. This is one of AWS’s most common enterprise messaging patterns.

      Real-World Example
         E-commerce Order System
         Order Service publishes “OrderPlaced” event to OrderTopic (SNS).
         SNS sends that message to:
            InventoryQueue → Inventory Service updates stock.
            BillingQueue → Billing Service processes payment.
            AnalyticsQueue → Analytics Service logs sales.
            EmailQueue → Email Service sends confirmation.
         Even if one service (e.g., Analytics) goes down:
            Other queues keep receiving messages.
            The Analytics queue keeps messages until the service is back up.
         All services are decoupled and don’t affect each other’s reliability.

      What if you want message ordering and delivery:
         Use SNS FIFO topic and SQS FIFO queue for orderring but only within the same message group.
         SNS FIFO Topic:
            Ensures messages are delivered to subscribers in the order they’re published (per MessageGroupId).
            Requires a MessageGroupId field for ordering.
         SQS FIFO Queues:
            Each subscriber (e.g., CricBuzz, CricHeroes) has its own FIFO queue.
            Guarantees exactly-once, ordered delivery per group.
      
      What is the “Fair Queue” Mechanism?
         The SQS Fair Queue is an internal scheduling algorithm used by FIFO queues to ensure fair message delivery across multiple MessageGroupIds.
         It means:
            SQS tries to deliver messages from different message groups in a balanced, round-robin-like manner, so that no single group monopolizes processing.
         What if queue is reading from 3 message groups and 1 message group load the queue with 10000 messages and other have only 10 or 20, now what will happen without a fair queue mechanism is message group 1 will starve the other message groups for a very long time. 
         SQS avoids this by using some fair queue strategies like round robin so that message is picked from each message group and no one starves for their execution.

   TL;DR Decision Guide
      You need…	                     Use
      Reliable background processing	SQS
      Multiple consumers for one event	SNS
      Message persistence with retries	SQS
      Instant alerts or notifications	SNS
      Ordered processing (FIFO)	      SQS FIFO
      Both reliability and broadcast	SNS + SQS

# JWT Authentication & Authorization
   What is JWT?
      JWT (JSON Web Token) is an open standard (RFC 7519) used for securely transmitting information between parties as a JSON object. It’s digitally signed, so the receiver can verify its authenticity and integrity.
      A JWT looks like this:
         xxxxx.yyyyy.zzzzz
      Header → algorithm & token type
      Payload → user data (claims)
      Signature → ensures data hasn’t been tampered with

   Example decoded JWT:
      Header:
      {
         "alg": "HS256",
         "typ": "JWT"
      }

      Payload:
      {
         "sub": "john.doe",
         "role": "ADMIN",
         "exp": 1736124800
      }

      Signature:
         HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)

   How JWT Authentication Works
      1-> User logs in with username/password.
      2-> Server verifies credentials using a database.
      3-> Server generates a JWT with user info and signs it using a secret/private key.
      4-> Client stores this JWT (typically in localStorage or cookies).
      5-> On subsequent requests, client sends the JWT in the Authorization header:
            Authorization: Bearer <token>
      6-> Server validates the token’s signature and expiration — no database lookup needed.
      7-> If valid, the user is authenticated and authorized based on roles/claims inside the token.

   JWT is used for both —
      It authenticates via token signature verification
      Authorizes by embedding roles/permissions inside the payload

   Before JWT: What Was Used
      Session-based Authentication
         When user logs in, the server creates a session record (stored in memory or DB).
         A session ID is stored in a cookie and sent with every request.
         The server uses this ID to look up the user session.

      Problems with Sessions:
         Server-side storage → not scalable (every server needs session info).
         Hard to scale horizontally → requires sticky sessions or shared cache (Redis).
         Difficult for APIs or mobile clients → cookies are browser-specific.
         Logout invalidation issues in distributed systems.
   
   JWT Limitations / Cautions
      Cannot easily revoke a token before expiry unless you maintain a blacklist.
      Sensitive info should never be stored in JWT payload (it’s only base64-encoded, not encrypted).
      Short expiry tokens + refresh tokens are used to mitigate security risks.
   
   What happens after the JWT is issued
      When a user logs in successfully:
         The server authenticates them (via DB check, password verification, etc.).
         The server creates a JWT that includes:
            User identity (sub or username), Roles/permissions, Expiry (exp)
         It digitally signs the token using a secret key (HMAC) or private key (RSA/ECDSA).

         Example (HMAC-SHA256):
            Signature = HMACSHA256(
               base64UrlEncode(header) + "." + base64UrlEncode(payload),
               SECRET_KEY
            )
         This SECRET_KEY is known only to the server (or trusted services).
   
      How the server verifies if a user is legitimate
         When the user sends an API request:
            GET /api/user/profile
            Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...
         The server does NOT trust the user blindly.

         Step 1. Extract the Token
            From the Authorization header:
            Bearer <JWT_TOKEN>

         Step 2. Decode the Token
            The server decodes the header and payload (base64-url decoding). It can now read data like username, role, expiry, etc. 
            But still does NOT trust it yet — anyone can modify this part.

         Step 3. Verify the Signature
            The server re-computes the token’s signature using its own secret/private key.

            Example for HMAC:
               expectedSignature = HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)

            Then it compares:
               expectedSignature == signature_from_token

            If they match → token was created by the trusted server (not forged).
            If not → reject request (401 Unauthorized).
            This proves authenticity and integrity:
            Authenticity → issued by trusted source
            Integrity → payload hasn’t been changed

         Step 4. Validate Token Claims
            The server then checks:
               exp → token not expired
               iss (issuer) → token from correct service
               aud (audience) → intended for this API
               nbf (not before) → valid start tim
               Custom claims → user roles, scopes, etc.
            If any of these validations fail → reject request.

         Step 5. Trust the User Identity
            Only if the above steps pass does the server consider:
               "Okay, this token is valid and belongs to user 'john.doe'."
            Now the user is authenticated and can be authorized for actions (like accessing /admin).
      
      Let’s consider possible attacks:
         Modifying token payload (e.g., changing role to ADMIN):
            Signature becomes invalid → server rejects
         Creating a fake token:                          
            Attacker doesn’t have the server’s secret key/private key → can’t generate a valid signature
         Replaying token from another user:
            Token identifies the original user (via sub), not attacker
         Expired token:
            Server checks exp and rejects it
         Stolen token:
            Can be mitigated with short expiry + refresh tokens + IP/device checks

# Concept of access and refresh token
   The Background: The Problem JWT Alone Doesn’t Solve
   Imagine you build an app using JWT authentication:
      When the user logs in, your backend issues a JWT (say, valid for 1 hour).
      The client (browser or mobile app) sends this JWT with each request.

   Now, two problems appear:
      Problem 1: Long token lifetime = security risk
         If a JWT is valid for a long time (say 7 days) and someone steals it, attacker can use it until it expires and JWTs can’t easily be revoked — they’re stateless.

      Problem 2: Short token lifetime = bad user experience
         If JWT expires too quickly (say 10 minutes), the user will have to log in again frequently — annoying UX.
   
   The Solution: Access Token + Refresh Token Pair
      To solve this, systems like OAuth2 introduced two tokens:
         Access Token: Used to access protected APIs (e.g. /api/user), TTL is Short (e.g. 5–15 minutes)
         Refresh Token: Used to get a new access token without logging in again, TTL is long (e.g. days or weeks)

         How It Works (Flow)
         Step 1: User Logs In
            User sends credentials (username + password) to auth server -> Server validates credentials.

         Step 2: Server Issues Two Tokens
            Access token → short-lived JWT for API access.
            Refresh token → long-lived, stored securely.
            Example response:
            {
               "access_token": "eyJhbGciOiJIUzI1NiIsInR...",
               "refresh_token": "def50200b93c1f...",
               "expires_in": 900
            }

         Step 3: Client Uses Access Token
            For each API call:
            Authorization: Bearer <access_token>
            Backend verifies and processes the request, explained above how the verification happens.

         Step 4: When Access Token Expires
            Client detects a 401 Unauthorized or expiry time reached.
            Then it sends a refresh request:
               POST /auth/refresh
               {
                  "refresh_token": "def50200b93c1f..."
               }
            Server verifies the refresh token → issues a new access token (and possibly new refresh token).

         Step 5: Continue Using the New Token
            User stays logged in seamlessly — no re-login required.
         
      Why It’s Secure
         Short-lived access tokens: Even if an attacker steals the access token, it’s only valid for a few minutes.

         Refresh token stored securely
            In an HttpOnly, Secure, SameSite cookie (web)
            In OS-secure storage (mobile)
            Since refresh tokens are not exposed to JavaScript, they’re hard to steal.

         Server can revoke refresh tokens
            Refresh tokens are stored (or their IDs) in a database — if the user logs out or a breach is detected, the server invalidates that refresh token so any future refresh attempts will fail.

         Optional “Refresh Token Rotation”
            Each time the client uses a refresh token:
               Server gives a new refresh token and the old one becomes invalid
               So if an attacker steals an old refresh token, it won’t work anymore.

      Real-World Analogy
         Think of, Access token as a temporary entry pass (valid for 10 minutes)
         Refresh token as your ID card that lets you request new passes from the reception without re-verifying identity
         If someone steals your temporary pass, they can only use it briefly.
         But if your ID card (refresh token) is stolen, the reception can deactivate it immediately.

# How do we invalidate a refresh token
   Since access tokens (JWTs) are short-lived and stateless, the server cannot “kill” them immediately once issued.
   So, the refresh token becomes the control point for session management.

   Common Strategies to Invalidate Refresh Tokens
      Approach 1: Store & Delete (Recommended for Opaque Tokens)
         Store each issued refresh token in a database table, e.g.:
            id	user_id	refresh_token(hashed)	expires_at	revoked
            1	42	      hash(xyz123)	         2025-11-10	false

         When the user logs out or you need to force logout:
            UPDATE refresh_tokens SET revoked = true WHERE refresh_token = <hash>
         Then, when a user tries to refresh:
            Server looks up the token in DB.
            If revoked = true or expired → reject.
            Else → issue new access (and possibly refresh) token.

         Supports token rotation, which is good.
         Slightly stateful (needs DB check), being stateless was the advantage of using JWT

      Approach 1: Maintain a “Revoked Token” Store (Blacklist)
         When a user logs out:
            Extract the JWT’s unique ID (jti claim).
            Add it to a revoked_token table or in-memory store (e.g. Redis) with an expiry equal to the token’s expiry.
         Every time a request comes in:
            Server verifies the JWT as usual.
            Then checks if jti exists in the revoked list.
            If yes → reject the request (401 Unauthorized).

         Works for stateless JWTs and it can revoke tokens immediately but requires lookup (Redis/DB) which reintroduceds some stateful mechanism.

      Approach 3: Token Versioning (a.k.a. User Session Version)
         Each user has a token_version stored in the DB
         When the user logs out:
            UPDATE users SET token_version = token_version + 1 WHERE id = 42;
         Now, for every incoming request:
            Decode JWT → get token_version
            Load current version from DB
            If mismatched → reject token

         Pros
            Stateless JWTs (no blacklist)
            Forces re-login for user
         Cons
            Invalidates all sessions for that user (not per-device logout)
            Requires DB lookup per request (can cache short-term)

# Dual-write problem
https://www.confluent.io/blog/dual-write-problem/

# HTTP status codes
   https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status#informational_responses

# Redis GeoIndex for location update and searching
   Redis GeoIndex is interesting because internally Redis doesn’t store latitude/longitude directly in a spatial tree (like R-tree). Instead, it converts geo locations into GeoHashes and stores them inside a Sorted Set (ZSET). This clever trick allows Redis to support fast geo queries using its existing sorted-set infrastructure.

   1. Core Idea Behind Redis GeoIndex
      Redis GEO features are built on top of Sorted Sets (ZSET).
      Sorted set structure:
         key -> {member, score}

      Example:
         drivers:locations
            member      score
            driver1     347892374923
            driver2     347892374999
            driver3     347892375100

      The score is actually a GeoHash value converted into a 52-bit integer.
      So Redis stores: driver_id → geohash_score

   2. Converting Lat/Lng to GeoHash
      When you run:
         GEOADD drivers:locations 77.5946 12.9716 driver123

      Redis does the following internally:

      Step 1 — Normalize coordinates
         Latitude  = -85.05112878 → 85.05112878
         Longitude = -180 → 180

      Step 2 — Convert to binary
         Example:
            lat  = 12.9716
            lng  = 77.5946

         Converted into binary representation.
         Example:
            lat bits:  1010101010...
            lng bits:  1101101101...

      Step 3 — Interleave bits (Morton encoding)
         Redis interleaves latitude and longitude bits.
         Example:
            lng_bit1
            lat_bit1
            lng_bit2
            lat_bit2
            lng_bit3
            lat_bit3
         Result
            101101011010101, this creates a single 52-bit number and this number is called: GeoHash score

      Step 4 — Store in Sorted Set
         Redis stores:
            ZADD drivers:locations score driver123

         Example internal structure:
            drivers:locations
            member      score
            driver123   38473920123
            driver456   38473920190
            driver789   38473921010

         Nearby locations have similar scores.

   3. Why GeoHash Works for Nearby Search
      GeoHash has a property which is: Nearby locations share similar prefixes.
      Example:
         tdr1v
         tdr1w
         tdr1x
      These represent neighboring areas because Redis stores them as numbers:
         tdr1v → 38473920123
         tdr1w → 38473920190
         tdr1x → 38473921010
      They appear close in sorted order which allows Redis to perform range queries efficiently.

   4. How Redis Finds Nearby Locations
   When you run: GEORADIUS drivers:locations 77.5946 12.9716 3 km

   Redis performs several internal steps.

      Step 1 — Convert search center to GeoHash
         Example:
            {center_lat,center_lng} → geohash

      Step 2 — Determine bounding box
         Redis calculates a square bounding box around the radius.
         Example:
            radius = 3 km
         Bounding box:
            min_lat
            max_lat
            min_lng
            max_lng

      Step 3 — Compute GeoHash ranges
         Redis calculates GeoHash ranges covering that area.
         Example:
            Range1
            Range2
            Range3
            Range4
            Range5
         These represent adjacent grid cells.

   Step 4 — Perform Sorted Set range queries
      Redis runs: ZRANGEBYSCORE drivers:locations
      For each GeoHash range which is extremely fast because Sorted Sets are implemented as Skip Lists.
      Time complexity:   O(log N + M)
      Where: N = total drivers, M = drivers returned

   Step 5 — Precise distance filtering
      GeoHash ranges include some false positives.
      Example:
         drivers inside bounding square
         but outside circular radius
      So Redis calculates exact Haversine distance:
      Formula:
         distance =
         2R * arcsin(
         sqrt(
            sin²((lat2-lat1)/2) +
            cos(lat1)*cos(lat2)*sin²((lon2-lon1)/2)
         )
         )
      Drivers outside the radius are removed.

   5. Redis GEO Commands
      Important commands:
         Add location
         GEOADD key longitude latitude member
         Find nearby members
         GEORADIUS key lng lat radius km
         Get distance
         GEODIST key member1 member2 km
         Get coordinates
         GEOPOS key member

   6. Why Redis GeoIndex Is Perfect for Driver Discovery
      Drivers move frequently which means location update every 5 seconds
      Operations needed: update location, find nearby drivers and rank drivers
      Redis advantages: In-memory speed | Geo queries built-in | fast updates | range queries using sorted sets

   Interesting fact:
   Uber initially used GeoHash like Redis, but later built a much more advanced system called H3 (hexagonal spatial indexing) for better geographic accuracy.