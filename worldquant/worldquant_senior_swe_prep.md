---
layout: simple
title: "WorldQuant Senior/Lead SWE — Checklists, Research, and Tracker"
permalink: /worldquant/worldquant_senior_swe_prep
---

# WorldQuant Senior/Lead SWE — Checklists, Research, and Tracker

> **Target role:** Python/backend/data-platform engineering; confirm the current description.
>
> **Timeline:** choose the [six-week platform sprint](worldquant_study_plan#six-week-platform-sprint) or [eight-week foundation route](worldquant_study_plan#unified-8-week-schedule). This page holds the checklists, historical research, question bank, and tracker; it does not maintain a separate schedule.
>
> **Start Date:** ___________  
> **Interview Date:** ___________

---

## Preparation areas and evidence boundaries

The historical notes below describe job listings recorded in November 2025 and older candidate reports, sometimes for quant-research rather than SWE roles. They were preserved during the merge, **not re-fetched or independently authenticated**. Listings can expire and interview formats vary. No table here establishes current hiring weights, rounds, architecture, or data scale.

Use the [integrated engineering guide](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/README.md) for detailed knowledge and the [CSES companion plan](worldquant_study_plan) for one shared schedule. The stars below are the older author's study-emphasis notes, not measured employer weights. Reprioritize them against the current role and your gaps.

| Area | Historical study emphasis (not hiring weight) | My Current Level (1–5) |
|---|---|---|
| Data Structures & Algorithms | ⭐⭐⭐⭐⭐ | |
| Python (production-grade, internals) | ⭐⭐⭐⭐⭐ | |
| System Design (distributed, ETL, data pipelines) | ⭐⭐⭐⭐⭐ | |
| Database / SQL (PostgreSQL, query optimization) | ⭐⭐⭐⭐⭐ | |
| API Design (REST / gRPC) | ⭐⭐⭐⭐ | |
| Network Protocols & Secure Communication | ⭐⭐⭐⭐ | |
| Data Engineering (ETL/ELT, Kafka, Airflow) | ⭐⭐⭐⭐ | |
| AI/LLM tooling (agentic workflows) | ⭐⭐⭐⭐ | |
| DevOps (Docker, CI/CD, observability) | ⭐⭐⭐ | |
| Quant/Finance domain awareness | ⭐⭐⭐ | |
| Behavioral / leadership / mentoring | ⭐⭐⭐ | |

---

## ✅ Topic Checklists

> Tick these off as your [chosen route](worldquant_study_plan) reaches each topic. Existing week numbers below refer to the **eight-week foundation route**, not the six-week sprint. Baseline coding is 2–3 full problems/week across both repositories; daily full problems require a larger budget.

### Integrated platform checkpoints (both routes)

- [ ] **Storage:** explain Parquet metadata/pruning, table/catalog boundaries, snapshots, retention, and measured layout trade-offs — [Week 1 knowledge](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-01-storage-lakehouse.md).
- [ ] **Python/memory:** trace copies/ownership, bound queues/state, choose concurrency, measure native/cgroup memory — [Week 2](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-02-python-performance.md).
- [ ] **Correctness/ingestion:** distinguish receipt from availability, test restatements/cutoffs and sink crash windows, pin release manifests — [Week 3](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-03-ingestion-correctness.md).
- [ ] **Distributed/global:** defend admission versus enforcement, fair scheduling, cache/version/entitlement keys, checkpoints and fenced recovery — [Week 4](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-04-distributed-global.md).
- [ ] **Coding:** test local median/VWAP/DAG/interval/limiter/cache references; explain numerical rank/EWMA/correlation/IC contracts — [Week 5](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-05-coding.md), [CSES quant companion](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/quant-research-coding.md).
- [ ] **Backend/operations:** request/session ownership, real-database tests, MVCC/index plans, outbox/Airflow intervals, API threats, Linux/observability — [foundation chapter](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/backend-data-foundations.md).
- [ ] **Leadership:** two truthful architecture narratives, five STAR+L stories, incident roles, mentoring, RFCs, final mocks — [Week 6](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-06-leadership.md).

These are preparation checkpoints. Proposed labs and local documentation tests are not operated-production experience.

### Python Mastery (Senior Level) — weeks 1–2

> The JD's must-have is Python mastery (language internals, performant and reliable code); `asyncio`, FastAPI, SQLAlchemy, pytest and mypy are listed as nice-to-have (see the Senior SWE JD below).

- [ ] **Advanced Python**: generators, decorators, context managers, metaclasses, descriptors
- [ ] **Concurrency**: `threading`, `multiprocessing`, `asyncio`, GIL implications, `concurrent.futures`
- [ ] **Performance**: `numpy`, `pandas`, profiling with `cProfile`, memory optimization, avoiding GIL bottlenecks
- [ ] **Testing**: `pytest`, mocking, property-based testing with `hypothesis`, test fixtures
- [ ] **Type hints**: `mypy`, `Protocol`, generics, type narrowing
- [ ] **Frameworks**: `FastAPI` (build a REST API), `SQLAlchemy` (ORM + raw SQL), `Flask` basics
- [ ] **Packaging**: `pyproject.toml`, virtual envs, `pip`, `poetry`
- [ ] **AI tooling**: practice using GitHub Copilot / Cursor / LLM agents in your workflow

**Key resource:** _Fluent Python_ by Luciano Ramalho (2nd ed.)

#### Notes & Learnings:
> _Add your notes here as you go_

---

### Data Structures & Algorithms — weekly problems and daily recall, weeks 1–8

**Target:** 2–3 full problems/week including any timed mixed set, plus brief daily invariant/mistake recall. Use 20–25-minute implementation drills for familiar patterns; learn new patterns untimed.

**LeetCode lists:** Blind 75 → NeetCode 150

| Topic | Status | Key Problems Solved |
|---|---|---|
| Arrays / Sliding Window | ⬜ | |
| Two Pointers | ⬜ | |
| Prefix Sums | ⬜ | |
| Trees / BFS / DFS | ⬜ | |
| Graphs / Dijkstra | ⬜ | |
| Topological Sort | ⬜ | |
| Heaps / Priority Queues | ⬜ | |
| Dynamic Programming (1D) | ⬜ | |
| Dynamic Programming (2D) | ⬜ | |
| Binary Search | ⬜ | |
| Sorting (custom comparators) | ⬜ | |

#### Problem Log:
| Date | Problem | Difficulty | Outcome | Notes |
|---|---|---|---|---|
| | | | | |

---

### System Design (Quant-Finance Flavor) — weeks 3–6

#### Core Concepts to Master (aligned with real JDs):
- [ ] **ETL/ELT pipeline design** — practice the role-relevant correctness and failure contracts, not an assumed topic ranking
- [ ] **Data streaming**: Kafka, event-driven architecture, producer/consumer patterns
- [ ] **Data orchestration**: Apache Airflow (DAGs, task dependencies, retries)
- [ ] **Distributed systems**: CAP theorem, consistent hashing, sharding, fault tolerance
- [ ] **Caching strategies**: Redis, in-memory lookup, cache invalidation
- [ ] **API design**: REST vs gRPC, clean and well-documented interfaces
- [ ] **Observability**: OpenTelemetry, Grafana, ELK stack, structured logging, distributed tracing
- [ ] **DevOps**: Docker, CI/CD (GitLab CI / Jenkins), Infrastructure-as-Code (Terraform/Ansible)

#### System Design Problems to Practice (directly from JD themes):
- [ ] Design a **large-scale ETL pipeline** that processes financial data (batch + streaming)
- [ ] Design a **data ingestion & normalization system** for multiple market data sources
- [ ] Design a **backtesting engine** for trading strategies
- [ ] Design an **event-driven alpha signal computation pipeline**
- [ ] Design a **portfolio risk calculation system** (distributed, low-latency)
- [ ] Design a **data warehouse** with point-in-time correctness
- [ ] Design a **microservice API** with observability (tracing, metrics, logging)
- [ ] Design a **workflow orchestration system** (like Airflow)

**Key resources:**
- _Designing Data-Intensive Applications_ by Martin Kleppmann — read chapters on data pipelines & stream processing
- ByteByteGo, Grokking System Design

#### System Design Notes:
> _Add your design sketches and key decisions here_

---

### Quant Finance Fundamentals — selected reading within week 6's budget

- [ ] **Alpha factors**: what they are, how they're researched (WorldQuant Brain platform)
- [ ] **Backtesting concepts**: look-ahead bias, overfitting, Sharpe ratio, drawdown
- [ ] **Market microstructure**: order books, bid/ask spread, market impact
- [ ] **Time series**: stationarity, autocorrelation, rolling windows, OHLCV data
- [ ] **Risk metrics**: VaR, beta, correlation matrices, factor models

**Optional:** explore [WorldQuant BRAIN](https://platform.worldquant.com/) if appropriate and permitted. Do not spend the baseline lab budget on an extra platform project or publish licensed data. Synthetic rank/EWMA/IC exercises are sufficient for practicing engineering contracts.

#### Quant Finance Notes:
> _Add your notes here_

---

### Mock Interviews + Behavioral — week 8 (draft STAR stories from week 4)

#### Behavioral (STAR Format) — Senior-Level Themes:
- [ ] Describe a system you designed from scratch under constraints
- [ ] How did you handle a production incident / data corruption?
- [ ] How do you mentor junior engineers?
- [ ] Tell me about a time you disagreed with a technical decision
- [ ] How do you balance speed vs. correctness?

#### My STAR Stories:
| Theme | Situation | Task | Action | Result |
|---|---|---|---|---|
| System Design | | | | |
| Production Incident | | | | |
| Mentorship | | | | |
| Technical Disagreement | | | | |
| Speed vs. Correctness | | | | |

#### Mock Interview Log:
| Date | Type | Platform | Outcome | Feedback |
|---|---|---|---|---|
| | DSA | | | |
| | System Design | | | |

---

## Shared weekly budget

Follow [the companion plan's budget and priorities](worldquant_study_plan#budget-and-priorities): 3 hours engineering lab/reading, 3 design/review, 2.5 coding/mistakes, and 1.5 leadership/mock feedback. Total **10 hours/week across both repositories**. Do not add a second daily schedule here. Reduce lab scope or optional reading if only eight hours are available; keep correctness tests.

---

## 🛠️ Resources

| Category | Resource | Status |
|---|---|---|
| Python Advanced | _Fluent Python_ (Ramalho), Real Python | ⬜ |
| DSA | LeetCode, NeetCode.io | ⬜ |
| DSA Theory | _CLRS_ Introduction to Algorithms | ⬜ |
| System Design | _DDIA_ (Kleppmann) | ⬜ |
| System Design | ByteByteGo, Grokking System Design | ⬜ |
| Quant Finance | WorldQuant Brain Platform | ⬜ |
| Quant Finance | _Quantitative Finance with Python_ (Fabozzi) | ⬜ |
| Mock Interviews | interviewing.io, Pramp, Exponent | ⬜ |
| kdb+/q | code.kx.com (free tutorials) | ⬜ |

---

## ⚡ WorldQuant-Specific Tips

> Historical interpretations of November 2025 listing notes. These are study suggestions, not independently verified current requirements or evidence of how interviews are scored.

1. **"Intellectual horsepower first"** — they explicitly say this. Show depth of thinking, not just correct answers.
2. **AI/LLM tooling is role-dependent** — some historical listings mention agents/copilots. Confirm current expectations; prepare a safe, tested workflow rather than assuming every SWE role requires it.
3. **Practice ownership evidence** — historical listings emphasize autonomy. Explain real decisions, constraints, outcomes, and lessons; that does not establish a specific interview round.
4. **Python internals matter** — not just syntax. Know `asyncio`, GIL, concurrency, `mypy`, `pytest`, `FastAPI`.
5. **ETL/data pipeline experience is central** — this is the core of the Senior SWE role.
6. **Kafka + Airflow are nice-to-have but recurring** — study at least the concepts and use cases.
7. **Quant finance is a bonus, not a barrier** — JDs say "finance experience is a plus but not required". But knowing alpha, backtesting, and OHLCV data still helps.
8. **Observability matters** — OpenTelemetry, Grafana, ELK. They run production systems and care about diagnosing them.
9. **Open-source / public portfolio explicitly mentioned** — have something on GitHub.
10. **C++ is recurring across many roles** — even Python roles say "willing to learn C++". Basic C++ knowledge helps.

---

## 🌐 Research Findings (from WorldQuant Official Job Listings — Nov 2025)

> Historical source attribution: [worldquant.com/career-listing](https://www.worldquant.com/career-listing/), recorded as November 2025. The quotations, role classifications, URLs, and compensation below were preserved, not re-verified during this merge. Treat them as research leads; ask for the current listing.

---

### 📋 Actual Job Description: Senior Software Engineer (Vietnam)

> **URL:** https://www.worldquant.com/career-listing/?id=4672066006  
> **Location:** Hanoi or Ho Chi Minh City, Vietnam

#### The Role (verbatim):
> _"Design, build, and operate large-scale data and ETL systems that power the firm's research and investment workflows. This is a high-autonomy role — you'll own critical systems end-to-end, make architectural decisions, and deliver solutions with minimal guidance."_

#### ✅ Hard Requirements (Must-Have):
- **8+ years** of professional software development experience
- **Python mastery** — language internals, performant & reliable code
- **System design** — distributed, scalable, fault-tolerant systems; event-driven architecture, caching, data partitioning
- **Data engineering** — ETL/ELT pipelines, batch + streaming, large-scale data processing
- **Database proficiency** — PostgreSQL/MySQL deep understanding, query optimization, strong SQL
- **API design** — REST / gRPC, clean and well-documented
- **Incident response** — root-cause analysis, production issue diagnosis, post-mortems
- **AI-agent readiness** — openness to LLM tools, AI coding agents as force multiplier

#### ⭐ Nice-to-Have (Will Make You Stand Out):
- Advanced Python internals: `asyncio`, `threading`, `multiprocessing`, `FastAPI`, `SQLAlchemy`, `pytest`, `mypy`
- Observability stack: metrics, structured logging, distributed tracing (OpenTelemetry, Grafana, ELK)
- DevOps: Docker, CI/CD (GitLab CI, Jenkins), Infrastructure-as-Code (Ansible, Terraform)
- Additional languages: **C++** (performance), **Scala/Spark** (distributed data), **Rust** (high-performance)
- Team leadership: sprints, code review, mentoring, stakeholder management
- Message queues & streaming: **Kafka**, Redis
- Data orchestration: **Apache Airflow**
- Frontend awareness: React, TypeScript
- **Financial services / quantitative finance background**
- Open-source contributions / public portfolio

---

### 📋 Actual Job Description: Senior Backend Engineer (Vietnam)

> **URL:** https://www.worldquant.com/career-listing/?id=4653484006  
> **Location:** Hanoi or Ho Chi Minh City, Vietnam

#### Hard Requirements:
- **5+ years** backend focus
- Data structures, algorithms, system design, software architecture
- Database proficiency — query optimization, schema design, data modeling
- Network protocols, API design, secure communication
- Full-stack understanding (frontend/backend interaction)
- **Production Python experience** (critical)
- Distributed systems design
- Containerization & orchestration
- Performance optimization & scalability

---

### 📋 Actual Job Description: Software Engineer (Vietnam — AI-Forward Team)

> **URL:** https://www.worldquant.com/career-listing/?id=4065713006  
> **Location:** Hanoi or Ho Chi Minh City, Vietnam

#### Key Highlights:
> _"This is an **AI-forward team**: LLMs and AI agents are part of our daily workflow — from writing and reviewing code, to automating operational toil, to building internal copilots and agentic tools."_

- **3–8 years** experience
- Python (preferred) or C++ on Linux/Unix
- Build data pipelines, computational frameworks, and quant strategy systems
- Work with Researchers and Quants as hands-on engineering partner
- Build and integrate **AI-powered tooling** — LLM agents, copilots, automation
- Experience with CI/CD, code version control
- Exceptional communication skills

---

### Historical author's theme summary across the sampled listings

| Theme | Frequency | Priority |
|---|---|---|
| Python (production-grade) | Every role | 🔴 Critical |
| Data structures & algorithms | Every role | 🔴 Critical |
| System design (distributed, scalable) | Every role | 🔴 Critical |
| Database / SQL proficiency | Every role | 🔴 Critical |
| ETL / Data pipelines | Senior roles | 🟠 High |
| API design (REST/gRPC) | Most roles | 🟠 High |
| AI/LLM tooling readiness | Newer roles | 🟠 High |
| Kafka / streaming | Senior roles | 🟡 Medium |
| Airflow / orchestration | Senior roles | 🟡 Medium |
| Docker / CI/CD / DevOps | Most roles | 🟡 Medium |
| C++ (performance) | Multiple roles | 🟡 Medium |
| Finance/quant domain knowledge | Nice to have | 🟢 Bonus |

---

### 🏢 Company Culture (from Job Descriptions)
- **"Intellectual horsepower first"** — they want smart thinkers, not checkbox checkers
- **High autonomy** — own systems end-to-end with minimal guidance
- **Academic + accountability** — curiosity meets delivery
- **AI-forward** — LLMs and agents are already part of daily engineering workflow
- **Cross-team collaboration** — work closely with Quants and Researchers
- **Continuous improvement mindset** — challenge conventional thinking

---

### Historical compensation note (different US Trading Systems role)
> US Base Pay: **$150,000 – $250,000 USD** (Software Engineer - Trading Systems, NY)  
> Vietnam compensation is not published but is competitive for the local market with full benefits package.

---

### Historical job-listing URLs (recorded Nov 2025; current status unchecked)

| Role | Location | URL |
|---|---|---|
| Senior Software Engineer | Vietnam | https://www.worldquant.com/career-listing/?id=4672066006 |
| Senior Backend Engineer | Vietnam | https://www.worldquant.com/career-listing/?id=4653484006 |
| Software Engineer (AI team) | Vietnam | https://www.worldquant.com/career-listing/?id=4065713006 |
| Backend Engineer | Vietnam | https://www.worldquant.com/career-listing/?id=4665338006 |
| Full Stack Engineer | Vietnam | https://www.worldquant.com/career-listing/?id=4658486006 |
| Quantitative Developer | Vietnam | https://www.worldquant.com/career-listing/?id=4703213006 |
| Senior Python Engineer (AI) | Budapest | https://www.worldquant.com/career-listing/?id=4425930006 |
| Senior Python Software Engineer | Budapest | https://www.worldquant.com/career-listing/?id=4652057006 |
| Software Engineer - Trading Systems | New York | https://www.worldquant.com/career-listing/?id=4062126006 |

---

## ❓ Interview Question Bank (Collected from Internet)

> **Historical source notes:** archived Glassdoor/Wayback reports, mainly 2012–2015; many were for Quant Researcher roles. The original notes report access restrictions on Glassdoor/Reddit/Blind. These reports were not retrieved or verified during this merge. Use the questions as practice, not confirmed current SWE questions.

---

### Historical candidate-reported interview sequence (not a current process)

The following is a preserved older account, not a sequence to expect for your role. Confirm online-test subjects, allowed tools/language, round count, and duration with the recruiter.

```
Step 1: Recruiter Phone Screen (resume/skills fit, 20–30 min)
     ↓
Step 2: Online Test (Linux/Unix + SQL + one programming language — Python/C++)
         → "Hands-on experience required, theory alone won't pass"
     ↓
Step 3: Technical Phone Interview (half technical, half behavioral, 1 hr)
     ↓
Step 4: Onsite / Final Interview (reported as 4–9 hours, multiple interviewers)
         → Code on paper (whiteboard-style), no IDE
         → Series of algorithm + probability + system design sessions
```

> **Difficulty:** Rated 3.6/5 — **"Hard"** on Glassdoor  
> **Interview experience split:** 28% Positive, 37% Neutral, 34% Negative  
> **Time to complete:** 1 week – 4+ months (varies by role)

---

### 💻 Technical Questions — Algorithms & Data Structures

> Sourced from archived Glassdoor reviews (all roles, 2012–2015)

| # | Question | Category | Difficulty |
|---|---|---|---|
| 1 | Find the 3rd largest item in an array without sorting. Generalize to Nth largest. | Arrays / Heap | Medium |
| 2 | Given N numbers, form all subsets of N-1 elements. Compute the product of each subset **without using division**. Do it in O(N). | Arrays / Prefix Products | Hard |
| 3 | Find the 2nd largest element in an array with the **minimum number of comparisons**. | Arrays / Tournament | Hard |
| 4 | Josephus Problem — given N people in a circle, every Kth person is eliminated. Find the survivor. | Arrays / Math | Hard |
| 5 | Deep copy vs shallow copy — explain the difference and implement. | Python / Memory | Medium |
| 6 | Pointer vs reference in C++ — when to use each. | C++ | Medium |
| 7 | Global variable vs local variable — how to access/modify a global from a local scope in Python. | Python | Easy |
| 8 | What is the difference between Matlab and C++ in terms of data storage? | CS Fundamentals | Medium |
| 9 | Write a compilable, bug-free algorithm on paper (no IDE). | Any DSA | Hard |
| 10 | Write a function that returns the Nth Fibonacci number. Optimize it. | DP / Recursion | Easy–Medium |

---

### 🎲 Probability & Math Questions

> Common in Quant Researcher interviews; may appear in SWE interviews at WorldQuant

| # | Question | Type |
|---|---|---|
| 1 | You roll 3 dice (each 1–6). What is the probability that the **maximum** of the three rolls is exactly P? | Probability |
| 2 | Fair coin: what is the **expected number of throws** to get N consecutive heads? Find a recurrence relation between p(n) and p(n+1). | Probability / Recurrence |
| 3 | You have a biased coin where P(heads) = 51%. Create an event with exactly **P = 25%** using this coin. | Probability |
| 4 | There are 5 points in an equilateral triangle of side 1. Prove there exist 2 points with distance ≤ 1/2. (Pigeonhole Principle; the bound is tight: vertices and edge midpoints are exactly 1/2 apart, so "< 1/2" is false) | Combinatorics / Proof |
| 5 | A calculator has all digit keys and arithmetic operators disabled. Only scientific functions (exp, log, sin, cos, arctan) work. It shows 0. Convert it to 2, then 3. | Math / Creativity |
| 6 | Given a random number from a **uniform distribution**, produce a random variable that is **normally distributed**. | Statistics / Simulation |
| 7 | With your wildest imagination — give 3 things that can predict the stock price. | Domain / Creativity |

---

### 🐍 Python / Programming Language Questions

| # | Question | Topic |
|---|---|---|
| 1 | Explain the difference between `copy` and `deepcopy` in Python. When would each fail? | Python Internals |
| 2 | How does the GIL affect multithreading in Python? When should you use `multiprocessing` instead? | Concurrency |
| 3 | What are Python generators? How do they differ from iterators and lists? | Python Internals |
| 4 | Explain Python's memory management. What is reference counting? | Python Internals |
| 5 | What is a decorator? Implement a timing decorator. | Python |
| 6 | Explain `asyncio` — how does the event loop work? | Async / Concurrency |
| 7 | What is the difference between `@staticmethod`, `@classmethod`, and instance methods? | OOP |
| 8 | How would you profile a slow Python script? Walk me through the process. | Performance |
| 9 | What happens when you do `import module` in Python? How does the import system work? | Python Internals |
| 10 | Explain type hints in Python. What is the difference between `Protocol` and `ABC`? | Typing |

---

### 🌐 Network Knowledge Questions

> Covers the JD requirement: _"Solid grasp of network protocols, API design, and secure communication implementations"_

#### 🔌 Network Protocols

| # | Question | Topic |
|---|---|---|
| 1 | Walk me through what happens when you type `https://api.worldquant.com/data` in a browser — from DNS to TLS handshake to response. | HTTP / TLS / DNS |
| 2 | What is the difference between TCP and UDP? When would you choose UDP over TCP in a financial system? | Transport Layer |
| 3 | Explain the TCP 3-way handshake. What happens during connection teardown (4-way)? | TCP |
| 4 | What is HTTP/2 and how does it differ from HTTP/1.1? What is HTTP/3 (QUIC)? | HTTP |
| 5 | What is the difference between a reverse proxy and a load balancer? Give an example of each (e.g., Nginx, HAProxy). | Infrastructure |
| 6 | Explain WebSockets. How do they differ from long-polling and SSE (Server-Sent Events)? When would you use each? | Real-time Comms |
| 7 | What is a CDN and how does it work? When is it NOT useful? | Networking |
| 8 | Explain the OSI model in plain terms. Which layers matter most for a backend engineer? | Fundamentals |

#### 🔧 API Design

| # | Question | Topic |
|---|---|---|
| 1 | Design a RESTful API for serving computed financial signals. How do you handle versioning (`v1`, `v2`)? | REST Design |
| 2 | What is the difference between REST, GraphQL, and gRPC? When would you choose gRPC for internal services? | API Paradigms |
| 3 | What are idempotency and safety in REST? Which HTTP methods are idempotent? | REST Semantics |
| 4 | How do you handle API rate limiting? Describe token bucket vs leaky bucket algorithms. | Rate Limiting |
| 5 | Design a pagination strategy for an API returning millions of financial records. Compare offset vs cursor-based pagination. | API Design |
| 6 | How do you design backward-compatible APIs? What breaks backward compatibility? | Versioning |
| 7 | What is an API gateway? What responsibilities should it own vs the individual service? | Architecture |
| 8 | How would you design a webhook system where your service pushes real-time events to clients? | Event-Driven |

#### 🔒 Secure Communication

| # | Question | Topic |
|---|---|---|
| 1 | Explain TLS 1.3 handshake. What changed from TLS 1.2? Why does it matter for latency-sensitive systems? | TLS / Security |
| 2 | What is mTLS (Mutual TLS)? How does it differ from one-way TLS? When would you use it in a microservices system? | mTLS |
| 3 | Explain JWT (JSON Web Token). What are the risks of storing JWTs in `localStorage` vs `httpOnly` cookies? | Auth / Security |
| 4 | What is OAuth 2.0? Explain the difference between Authorization Code flow and Client Credentials flow. | OAuth |
| 5 | What is the difference between authentication and authorization? Give an example of each in a financial API. | Security Fundamentals |
| 6 | How do you prevent common API vulnerabilities: SQL injection, SSRF, IDOR, and excessive data exposure? | API Security |
| 7 | What is certificate pinning? When is it useful and when is it a maintenance burden? | TLS / Mobile |
| 8 | How do you securely store API keys and secrets in a production system? Compare env vars, Vault, AWS Secrets Manager. | Secrets Management |

#### 💡 Key Concepts Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                    NETWORK KNOWLEDGE MAP                            │
├─────────────────┬───────────────────────────────────────────────────┤
│ PROTOCOLS       │ TCP/IP, UDP, HTTP/1.1, HTTP/2, HTTP/3 (QUIC),     │
│                 │ WebSocket, DNS, TLS 1.2/1.3                        │
├─────────────────┼───────────────────────────────────────────────────┤
│ API DESIGN      │ REST (idempotency, versioning, pagination),        │
│                 │ gRPC (protobuf, streaming), GraphQL, WebHooks,     │
│                 │ Rate limiting (token bucket), API Gateway          │
├─────────────────┼───────────────────────────────────────────────────┤
│ SECURITY        │ TLS handshake, mTLS, JWT, OAuth 2.0,              │
│                 │ OWASP Top 10 (SSRF, IDOR, injection),             │
│                 │ Secrets management (Vault, AWS SSM)                │
└─────────────────┴───────────────────────────────────────────────────┘
```

#### 🔑 Must-Know Code Patterns

```python
# sketch: signals_pb2*, token, and the URLs are placeholders
# ── Secure HTTPS request with timeout + retry ──────────────────────
import httpx
from tenacity import retry, retry_if_exception_type, stop_after_attempt, wait_exponential

# Retry only transient transport errors; a 4xx from raise_for_status should fail fast.
@retry(
    retry=retry_if_exception_type(httpx.TransportError),
    stop=stop_after_attempt(3),
    wait=wait_exponential(min=1, max=10),
)
def fetch_signal(url: str, api_key: str) -> dict:
    with httpx.Client(timeout=5.0, verify=True) as client:
        response = client.get(
            url,
            headers={"Authorization": f"Bearer {api_key}"},
        )
        response.raise_for_status()
        return response.json()

# ── gRPC client (stub pattern) ──────────────────────────────────────
import grpc
import signals_pb2_grpc, signals_pb2

with grpc.secure_channel(
    "signals.worldquant.internal:443",
    grpc.ssl_channel_credentials()
) as channel:
    stub = signals_pb2_grpc.SignalServiceStub(channel)
    response = stub.GetSignal(signals_pb2.SignalRequest(id="alpha_001"))

# ── JWT decode + verify (never trust without verification) ──────────
import jwt  # PyJWT

SECRET = "from-vault-not-hardcoded"
payload = jwt.decode(
    token, SECRET,
    algorithms=["HS256"],                     # pin the algorithm list
    audience="signals-api", issuer="https://auth.example.com",
    options={"require": ["exp", "iss", "aud"]},
)   # PyJWT checks exp automatically; aud/iss only when you pass them

# ── Rate limiter (token bucket) ─────────────────────────────────────
import time
from threading import Lock

class TokenBucket:
    def __init__(self, rate: float, capacity: float):
        self.rate = rate          # tokens per second
        self.capacity = capacity
        self.tokens = capacity
        self.last = time.monotonic()
        self._lock = Lock()

    def consume(self, n: int = 1) -> bool:
        with self._lock:
            now = time.monotonic()
            self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
            self.last = now
            if self.tokens >= n:
                self.tokens -= n
                return True
            return False
```

#### 🗂️ WorldQuant-Specific Scenarios to Prepare

| Scenario | What to Discuss |
|---|---|
| Internal microservices communication | gRPC + mTLS, protobuf schemas, service mesh (Istio) |
| Serving financial signals via API | REST versioning, cursor pagination, rate limiting, caching (Redis) |
| Real-time market data ingestion | WebSocket / TCP streams, backpressure, Kafka consumers |
| Securing research platform APIs | OAuth 2.0 Client Credentials, API Gateway, JWT validation |
| Secret rotation in production | HashiCorp Vault dynamic secrets, AWS Secrets Manager, no hardcoded keys |

---

### 🗄️ Database / SQL Questions

| # | Question | Topic |
|---|---|---|
| 1 | What is the difference between `INNER JOIN`, `LEFT JOIN`, and `FULL OUTER JOIN`? | SQL Basics |
| 2 | How would you optimize a slow SQL query? Walk me through your process. | Query Optimization |
| 3 | Explain database indexes — when do they help? When can they hurt? | Indexing |
| 4 | What is the difference between OLTP and OLAP? | DB Design |
| 5 | Design a schema for storing financial tick data (OHLCV) at scale. | Schema Design |
| 6 | What is query plan analysis? How do you use EXPLAIN in PostgreSQL? | Performance |
| 7 | What is the difference between a clustered and non-clustered index? (PostgreSQL has no maintained clustered index — `CLUSTER` is a one-time reorder; MySQL InnoDB clusters by primary key.) | Indexing |
| 8 | Write a SQL query to find the top 3 most traded stocks by volume in the last 7 days. | SQL |

---

### 🏗️ System Design Questions

> Practice scenarios inspired by historical role themes. Volumes and architectures are hypothetical; no topic likelihood or company-scale claim is established.

| # | Question | Focus Area |
|---|---|---|
| 1 | Design a **large-scale ETL pipeline** that ingests data from 10+ sources, normalizes it, and stores it for downstream research. | ETL / Data Engineering |
| 2 | Design a **real-time streaming system** for market data (millions of events/sec). How do you handle late events, deduplication, and backpressure? | Kafka / Streaming |
| 3 | Design a **backtesting engine** for quantitative trading strategies. How do you avoid look-ahead bias? | Quant / Data |
| 4 | Design a **distributed job scheduler** (like Apache Airflow). How do you handle failures, retries, and dependencies? | Orchestration |
| 5 | Design an **API service** that serves computed financial signals to downstream consumers. How do you handle caching, rate limiting, and versioning? | API / REST |
| 6 | You have a data pipeline that processes 1TB of daily market data. Walk me through how you'd architect the storage, processing, and serving layers. | Data Architecture |
| 7 | How would you add **observability** (logging, metrics, tracing) to an existing microservice? What tools would you use? | Observability |
| 8 | Design a **schema migration system** for a production database with no downtime. | DB / DevOps |

---

### 🖥️ Linux / DevOps Questions

> Linux/Unix practice inspired by older reports; inclusion in the current online test is unconfirmed.

| # | Question | Topic |
|---|---|---|
| 1 | How do you compress and decompress files in Linux? (`tar`, `gzip`, `zip`) | Linux |
| 2 | What is the difference between a process and a thread in Linux? | OS Fundamentals |
| 3 | How do you monitor CPU and memory usage in Linux? (`top`, `htop`, `ps`, `vmstat`) | Linux |
| 4 | Explain file permissions in Linux — what does `chmod 755` mean? | Linux |
| 5 | How do you find all files modified in the last 24 hours? | Linux / Shell |
| 6 | What is the difference between `fork()` and `exec()` in Unix? | OS / Systems |
| 7 | How would you kill a process that is hanging? | Linux |
| 8 | What is the difference between a hard link and a soft link? | Linux |
| 9 | Write a shell script that monitors a log file and alerts when it reaches 1GB. | Shell Scripting |
| 10 | Explain Docker — how does containerization differ from virtualization? | DevOps |

---

### 🧑‍💼 Behavioral Questions

> Practice prompts adapted from older reports; the current behavioral format and duration are unconfirmed.

| # | Question | Senior-Level Angle |
|---|---|---|
| 1 | Tell me about a system you designed from scratch. What tradeoffs did you make? | Ownership / Architecture |
| 2 | Describe a time you handled a production incident. What was your process? | Incident Response |
| 3 | Tell me about a time you disagreed with a technical decision. What did you do? | Communication |
| 4 | How do you mentor junior engineers? Give a concrete example. | Leadership |
| 5 | Describe a project where you had ambiguous requirements. How did you proceed? | Autonomy (this is KEY at WQ) |
| 6 | Tell me about the most complex system you've worked on. How did you manage its complexity? | Technical Depth |
| 7 | Have you worked with AI tools (LLMs, Copilot, etc.) in your workflow? How? | AI-Forward Culture |
| 8 | How do you balance writing fast code vs correct code? Give an example. | Engineering Values |
| 9 | Tell me about a time you improved the performance of a system significantly. | Impact |
| 10 | What do you know about WorldQuant and what interests you about the role? | Culture Fit |

---

### Historical online-test account (not a confirmed current format)

Do not combine this older Linux/SQL/language account with the hedge-fund guide's coding-OA account as if both are required stages.

```
Section 1: Linux / Unix (command-line, file system, process management)
Section 2: SQL (queries, optimization, schema design)
Section 3: Programming Language — your choice (Python or C++)
           → "Hands-on experience required" — syntax alone won't pass
           → Expect to write actual working code, not pseudocode

Duration: ~2–4 hours total
Format: Practical coding + multiple choice + short answer
```

---

## Six-week platform progress tracker

| Week | Focus | Evidence / tested contract | Coding review | Narrative / mock feedback | Blocker |
|---|---|---|---|---|---|
| 1 | Storage/lakehouse + SQL plans | | | | |
| 2 | Python/memory + ownership | | | | |
| 3 | Availability/ingestion + backfills | | | | |
| 4 | Distributed fairness/recovery | | | | |
| 5 | Coding + quant contracts | | | | |
| 6 | Leadership + final loop | | | | |

## Eight-week foundation progress tracker

Use only the tracker matching your chosen route. Keep one [shared mistake/evidence log](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/quant-research-coding.md#8-connect-coding-to-design-and-leadership); link its artifacts rather than counting the same work twice.

| Week | Focus | LeetCode Solved | Mock Interviews | Key Win | Blocker |
|---|---|---|---|---|---|
| 1 | Python internals + asyncio | | | | |
| 2 | FastAPI + SQLAlchemy + pytest | | | | |
| 3 | SQL + PostgreSQL | | | | |
| 4 | Kafka + idempotent ingestion | | | | |
| 5 | ETL/Airflow + backfills | | | | |
| 6 | Financial system design + quant basics | | | | |
| 7 | Network/security + low-level design | | | | |
| 8 | Mocks + behavioral | | | | |

---

## 💡 Key Insights & "Aha" Moments

> _Running list of important things you learn during prep_

- 
- 
- 

---

_Last updated: ____________
