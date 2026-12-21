# Kashiling Bhusnar - Developer Portfolio

> **Backend Software Engineer** specializing in Java 17, Spring Boot, Microservices Architecture, Terraform IaC, and AWS Cloud Deployments.

Live Portfolio: [https://kashilingportfolio.vercel.app/](https://kashilingportfolio.vercel.app/)

---

## Projects Showcased

### 1. DairyAI Nexus – Cloud-Based SaaS Dairy ERP & Telemetry Platform
- **Timeline:** Feb 2026 – Present
- **Live App:** [dairy-ainexusfrontend.vercel.app](https://dairy-ainexusfrontend.vercel.app)
- **JMeter Reports:** [SmartDairy Load Benchmarks](https://kashilingbhusnar21.github.io/SmartDairy-Multi-tenant-System-/)
- **GitHub:** [SmartDairy-Multi-tenant-System-](https://github.com/kashilingbhusnar21/SmartDairy-Multi-tenant-System-)
- **Tech Stack:** Java 17, Spring Boot 3.3.5, Spring Security, Spring AI (Groq), Spring Data JPA, MySQL 8.4 (RDS), Redis, Docker, NGINX, AWS (EC2, ALB, ASG, RDS), GitHub Actions, JUnit 5, Mockito, Apache JMeter
- **Highlights:**
  - Multi-tenant SaaS ERP (React on Vercel, REST APIs behind NGINX SSL/rate limiting on AWS EC2) with JWT RBAC, tenant-scoped JPA isolation, and Device-API-Key M2M telemetry ingestion.
  - Concurrency-safe `@Transactional` financial ledger in MySQL 8 using pessimistic row locking (`FOR UPDATE`), `BigDecimal`, and composite `UNIQUE` idempotency constraints.
  - Trilingual Groq AI assistant (English, Hindi, Marathi) via Spring AI `ChatClient` with prompt guardrails and localized fallback responses.
  - 3-AZ AWS ALB & ASG (`t3.small`, RDS MySQL 8.4 + Redis) JMeter benchmarks:
    - 20,000 Redis reads (5,000 users): `0.00%` error, `16ms` P95 / `38ms` P99 (`10.8ms` avg)
    - 34,492 mixed GET/POST (300 users): `0.00%` error, `140.2 req/s`
    - 100,000-request 15s burst: `1,212 req/s`, `8.27%` HTTP 504/500/502 errors (isolating Tomcat thread-pool contention and ASG cold-start limits)
  - GitHub Actions CI/CD gated by 85 JUnit 5 & Mockito unit tests (+3 local MySQL 8 concurrency tests), deploying to EC2 via `systemd` with JAR backup and `/actuator/health` rollback.

### 2. CodeArena – Microservices-Based Code Execution & DSA Platform
- **Timeline:** July 2026 – Present
- **Live App:** [code-execution-platform-puce.vercel.app](https://code-execution-platform-puce.vercel.app)
- **GitHub:** [code-execution-platform](https://github.com/kashilingbhusnar21/code-execution-platform)
- **Tech Stack:** Java 17, Spring Boot 4.1.1, Spring Security, Spring Data JPA, Microservices, React, RabbitMQ (DLX/DLQ), Docker (Multi-Stage & DooD), MySQL 8, AWS S3, Terraform, NGINX (Let's Encrypt SSL), GitHub Actions, SSE
- **Highlights:**
  - **Phase 0 (Production Readiness):** Removed hardcoded DB password, externalized `CORS_ALLOWED_ORIGINS`, added Spring Boot Actuator (`/actuator/health`), fixed `BASE_FOLDER` startup order in `code-worker`, and aligned `code.result.queue` DLX/DLQ config.
  - **Phase 1 (Containerization):** 2-stage Dockerfiles (`code-api` non-root JRE 17; `code-worker` JRE 17 + `docker-cli` DooD) with `.dockerignore`, layer caching, and full `docker-compose.yml` stack (`mysql`, `rabbitmq`, `code-api`, `code-worker` + 6 warm sandboxes).
  - **Phase 2 (Terraform AWS, SSL & Vercel):** 14 AWS resources in `eu-north-1` (VPC, 2 subnets, IGW, RT, Security-Group chaining on port `5672`, least-privilege S3 IAM Instance Profile, 2 `t3.small` EC2s with `user_data` Docker bootstrap). NGINX + Let's Encrypt SSL (`443`) on `codearena-kashiling.duckdns.org` (`proxy_buffering off` on `/api/code/stream/`) connected to Vercel via `vercel.json` rewrites.
  - **Phase 3 (GitHub Actions CI/CD):** 2-job workflow (`.github/workflows/ci-cd.yml`) compiling both services on PRs/pushes, pushing commit-SHA-tagged images to Docker Hub (`kashiling21/*`) on `main`, SSH-deploying to Core & Worker EC2s, verifying `/actuator/health`, and pruning stale images.
  - **Engine & Sandbox:** RabbitMQ manual acks/bounded retries/DLQ, SSE streaming with status-polling fallback, Strategy-pattern `CodeExecutor` beans (`JavaExecutor`, `PythonExecutor`, `CppExecutor`), 6 warm containers (`poolSize=2` per language) with `--cpus=1`, `--memory=256m`, `--pids-limit=50`, `--network=none`, and 100+ DSA problems / 400+ test cases.

---

## Technical Skills
- **Languages:** Java 17, SQL, JavaScript (ES6+), HTML5, CSS3
- **Backend & Architecture:** Spring Boot (3.3.5 / 4.1.1), Spring Security, Spring AI (Groq ChatClient), Spring Data JPA (Hibernate), Microservices, REST APIs, JWT/RBAC, Multi-Tenancy, RabbitMQ (DLX/DLQ), SSE
- **Cloud, DevOps & DB:** AWS (EC2, ALB, Auto Scaling, RDS, S3, IAM), Terraform (IaC), Docker (Multi-Stage & DooD), NGINX (Let's Encrypt SSL & Rate Limiting), MySQL 8, Redis, Vercel, GitHub Actions (CI/CD), Docker Hub, Linux/systemd
- **Testing & Tools:** JUnit 5, Mockito, MockMvc, Apache JMeter, MySQL 8 Concurrency Testing, Git, GitHub, Maven, Postman, IntelliJ IDEA

---

## Education & Achievements
- **MCA:** PES's Modern College of Engineering (MCOE), Pune (Sep 2025 – Present | Expected 2027 | CGPA: 8.05)
- **B.Sc.:** Raje Ramrao Mahavidyalaya, Jath (Aug 2022 – Jun 2025 | CGPA: 8.06)
- **DairyAI Nexus Recognition:** Selected for the SPPU University-Level Avishkar Research Competition (Nov 2026); nominated by PES MCOE for the AICTE R&D Grant.
- **Database Management Systems Virtual Internship:** Completed via EduSkills in collaboration with AICTE.
- **NPTEL Elite Certification:** Programming in Java, awarded by IIT Kharagpur.
- **Advanced Java Systems Training:** EduPyramids, SINE IIT Bombay.

---

## Contact
- **Email:** [kashilingbhusnur@gmail.com](mailto:kashilingbhusnur@gmail.com)
- **Phone:** +91 93560 44178
- **Location:** Pune, Maharashtra, India
- **LinkedIn:** [linkedin.com/in/kashilingbhusnar](https://linkedin.com/in/kashilingbhusnar)
- **GitHub:** [github.com/kashilingbhusnar21](https://github.com/kashilingbhusnar21)
