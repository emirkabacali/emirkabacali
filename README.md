### Emir Kabacalı

Computer Engineering student (3rd year, Recep Tayyip Erdoğan University) focused on **backend development**.
I build REST APIs and the parts around them: relational databases, background jobs, tests and containerized setups.

Open to backend internships for Summer 2027.

#### Selected work

**[Uptime Monitor](https://github.com/emirkabacali/uptime-monitor)** — website and API monitoring service  
Scheduled checks run on Celery workers; a state machine opens an incident after repeated failures
and sends Telegram alerts only on state changes. Uptime and p95 latency are computed in SQL.
Runs with Docker Compose and is tested in GitHub Actions CI.  
`Python` `FastAPI` `PostgreSQL` `Celery` `Redis` `Docker`

**[SeatLock](https://github.com/emirkabacali/seatlock)** — ticket booking API that never sells a seat twice  
Reproduces the double-booking race condition in a test, then fixes it with optimistic and pessimistic
locking plus Redis seat holds. Idempotent payments, JWT auth, 108 tests with Testcontainers.  
`Java` `Spring Boot` `PostgreSQL` `Redis`

**[FleetFlow](https://github.com/emirkabacali/fleetflow)** — fleet management REST API  
Layered architecture with DTOs, centralized error handling and a trip lifecycle state machine.  
`Java` `Spring Boot` `PostgreSQL`

#### Other projects

**[SmishGuard-TR](https://github.com/emirkabacali/smishguard-tr)** — explainable SMS phishing detection for Turkish messages
(TF-IDF + logistic regression combined with a rule engine)  
**[Local LLM Agent](https://github.com/emirkabacali/local-llm-agent)** — tool-calling agent on a local model, built without frameworks

#### Currently
Learning Linux and Docker in depth and preparing Uptime Monitor for its first deployment.

#### Contact
tremirkabacali@gmail.com
