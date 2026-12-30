# Kota Sandeep Kumar

**Backend & Distributed Systems Engineer**  
Final-year B.Tech CSE @ VIT Vellore (2027)

I build backend systems that stay correct under concurrency and failure: distributed transactions, raw JDBC concurrency engines, low-level caching servers, chunked file storage, and applied AI backends.

## Verified Projects

| Project | Stack | Measured Results & Guarantees |
|---|---|---|
| **[Core Java Inventory Engine](https://github.com/sandeep2421-hub/core-java-inventory-engine)** | Core Java 17, Raw JDBC, MySQL | Custom bounded JDBC pool, optimistic CAS locking, idempotency, reverse time-travel replay. 12 unit + 5 MySQL IT tests. Benchmark: **188,221 CAS attempts, 2,996 successes, 185,225 optimistic conflicts, 0 rollbacks**. |
| **[Distributed E-Commerce Microservices Platform](https://github.com/sandeep2421-hub/mini-amazon)** | Python, FastAPI, Next.js, MySQL, Docker | Orchestration-Based Saga Pattern with compensating rollbacks. Optimistic Locking + idempotency keys. **500+ concurrent checkout requests, 0 double-bookings**. |
| **[High-Performance In-Memory Key-Value Store](https://github.com/sandeep2421-hub/mini-redis-core-java)** | Core Java 17, Sockets, Multithreading | 16-thread TCP server, custom O(1) LRU cache (HashMap + DoublyLinkedList), ReentrantReadWriteLock, TTL sweeper, web dashboard. **13.5M+ direct reads/sec, 59k+ TCP reads/sec, 71k+ mixed ops/sec, 0 errors**. 7 JUnit tests. |
| **[Distributed Cloud File Storage System](https://github.com/sandeep2421-hub/mini-drive)** | Java 17, Spring Boot 3, MySQL, JPA | 5 MB chunking up to 200 MB, SHA-256 deduplication (HTTP 409 before disk writes), StreamingResponseBody 8 KB buffer for O(1) memory, HikariCP transaction separation. **18 JUnit 5 tests**. |
| **[FusionFlowAI — Urban Traffic Predictor](https://github.com/sandeep2421-hub/FusionFlowAI)** | Python, XGBoost, FastAPI, Next.js | Dual XGBoost architecture (historic vs weather-fused). **R² 0.866 → 0.962, RMSE 5.62 → 3.00 (46.6% improvement)**. Admin panel with live weather simulation and on-demand retraining. |

## Research

**"Real-Time Data Fusion for Urban Traffic Prediction"** — submitted to IEEE INDICON 2026 (Paper ID 2468).

## Stack

Java 17 · Core Java Concurrency · Spring Boot · Raw JDBC · Python · FastAPI · MySQL · Docker · Git · Linux

## Links

- LinkedIn: [linkedin.com/in/kota-sandeep-kumar-a13b8a379](https://linkedin.com/in/kota-sandeep-kumar-a13b8a379)
- Email: kotasandeepkumar2006@gmail.com
- Portfolio: [https://kota-sandeep-kumar-portfolio.vercel.app/](https://kota-sandeep-kumar-portfolio.vercel.app/)
