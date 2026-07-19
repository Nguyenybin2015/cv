# Nguyen Y Bin

**DevOps Engineer**  
Backend · Node.js · GCP / AWS · CI/CD · Containers · SRE-minded

nguyenybin2015@gmail.com | (+84) 788 77 9029 | [GitHub](https://github.com/Nguyenybin2015) | [Portfolio](https://www.nibies.space) | [LinkedIn](https://www.linkedin.com/in/nguyen-y-bin-0309)  
Ho Chi Minh City, Vietnam · On-site / Hybrid / Remote

## Summary

DevOps and backend engineer with hands-on ownership of production systems from application code to cloud delivery. Experienced in Node.js (NestJS, Express, Koa), relational and search data stores, background workers, and object storage. At Estuary Solutions, contributed to e-commerce, loyalty, and pharmaceutical platforms with **350k+ active users** on loyalty. Operates live GCP products: [WordFight](https://wordfight.online) (**10k+ active users** — Cloud Run, Artifact Registry, Firebase Hosting, Cloudflare) and [Ezpic](https://ezpic.one) (Cloud Run, Compute Engine Spot, Firebase Hosting). Comfortable with Docker / Swarm / Kubernetes, GitHub Actions, Terraform, observability (Prometheus, Grafana, ELK), and startup cloud ops on GCP + Cloudflare (Builden credits: Google Cloud **2000 USD**, Cloudflare for Startups **10000 USD**). Focus: reliable deploys, operable services, and cost-aware infrastructure.

---

## Skills

### Backend

- Node.js (NestJS, Express, Koa, Bun)
- Languages: JavaScript, TypeScript, Python
- REST & gRPC APIs, authentication/authorization, RBAC
- Databases: PostgreSQL, MySQL, Elasticsearch, Redis
- ORMs: TypeORM, Sequelize
- Message brokers: Redis Pub/Sub, MQTT, Apache Kafka, RabbitMQ
- Background jobs: Bull Queue, cron

### DevOps and Cloud

- Containers: Docker, Docker Compose, Docker Swarm, Kubernetes
- GCP: Cloud Run, Compute Engine Spot, Artifact Registry, Firebase Hosting
- AWS: S3, EC2, Lambda; MinIO
- Edge / hosting: Cloudflare (DNS / CDN / edge)
- CI/CD: GitHub Actions, ArgoCD, Playwright
- Monitoring: Prometheus, Grafana, ELK Stack
- IaC: Terraform; multi-env promotion patterns

### Additional

- Frontend: React, Next.js, React Native, Vite, Tailwind CSS
- Tools: Git, Postman, Swagger, Supabase, Auth0, Stripe, Prisma, Streamlit
- OCR / Document AI, AI chatbots, business insights
- Languages: Vietnamese (native), English (professional)

---

## Experience

### Co-founder and CTO · [Builden](http://builden.com.vn/)
**04/2026 - Present** · Ho Chi Minh City, Vietnam

Technical leadership for an AI application studio — product backends, cloud, and delivery standards.

- Define technical architecture and delivery standards for multi-client AI products; own service boundaries, environments, and release habits
- Design GCP-oriented cloud layout and migrate legacy infrastructure to GCP, consolidating studio workloads and leveraging cloud credits
- Secured and apply startup cloud credits: Google Cloud **2000 USD** and Cloudflare for Startups **10000 USD** for production hosting, edge, and cloud usage
- Optimize CI/CD pipelines and integrate automated Playwright testing, reducing testing infrastructure costs by 60%
- Formulate SLA/SLO metrics targeting 99.9% uptime; implement Docker/Kubernetes container monitoring and automated database backup strategies to ensure resilient client delivery

### Full Stack Engineer · [Stitch Digital Solutions Limited](https://www.stitchcrm.services/)
**11/2025 - Present** · Hong Kong SAR · Remote

**Stitch CRM Platform** — multi-tenant CRM for bespoke tailoring (clients, measurements, orders, fabrics, suppliers). Thailand & Hong Kong.  
Stack: **React + TypeScript + Vite**, **Express + Prisma + PostgreSQL**, Supabase, Auth0, Stripe, Redis, Google Cloud (Storage, Vision / Document AI, Batch).

- **CRM domain:** clients & body measurements, order lifecycle, fabric library/collections, supplier flows, calendar, team/RBAC, multi-language (EN / TH / zh-HK)
- **AI Chatbot:** chat orchestrator, intent parsing, query/actions on CRM data, conversation history, AI usage/credit tracking and provider config
- **AI Insights:** business insights engine and Insights UI — analytics for tailoring operations (orders, clients, operational signals)
- **OCR import:** bulk order/measurement document pipeline (Document AI / Form Parser + LLM structuring, image preprocessing, field resolution to tenant configs, provisional client review, Cloud Batch workers)
- Backend APIs on Express/TypeScript; React frontend modules; GCS for files; Redis caching; staging/production deploy on GCP; CI/CD and monitoring for remote delivery
- Collaborate with product and BI across distributed teams; ship incremental CRM and AI features to production

### Backend Developer · [Estuary Solutions](https://estuary.solutions/)
**04/2024 - Present** · Ho Chi Minh City, Vietnam · On-site · Full-time

Production e-commerce, loyalty, and industrial logistics systems.

- Develop and maintain e-commerce platforms, loyalty programs, and industrial tracking systems serving **350k+ and 40k+ active users** on loyalty
- Build core loyalty and logisitic tracking features: member registration/OTP authentication, referral program, QR code promotional scanning, point-to-product redemptions, real-time leaderboard aggregation, lucky wheel and cooking gamification engines, checkout queues, order return/refund pipelines, dynamic QR code identification, and industrial scanner SDK integrations
- Design and implement REST APIs with NestJS, Express, Koa, and Sequelize; collaborate with product, business, and QA in Agile delivery
- Run high-throughput background processing with Bull/BullMQ and scheduled cron jobs; isolate client API runtimes from async worker/task schedulers to prevent bottlenecks, and build resilient Google Drive CSV sync workers
- Optimize database schemas and queries on PostgreSQL, MySQL, and Elasticsearch to handle intensive user logs, checkout transaction queues, and production batch lots; design and implement PostgreSQL materialized views for high-performance reporting query optimization
- Deploy gRPC for high-performance communication between microservices, and establish application observability and distributed tracing using OpenTelemetry and Jaeger
- Integrate object storage (AWS S3, MinIO, blob storage patterns); apply Docker and Kubernetes for packaging and deployment
- Build internal utilities in Python (Streamlit) for operational and business workflows

### Freelance Backend Developer and Research Assistant · Self-employed and Vietnam Aviation Academy
**08/2023 - 03/2024**

- Deliver backend solutions for small businesses using Node.js and Python
- Participate in technology competitions and IoT innovation projects; research ML applications for aviation systems
- Develop prototypes for Smart Airport passenger support and Smart Drowning Rescue; Smart Airport covered by VnExpress
- Collaborate on funded research projects and technical publications

### Backend Developer · ePlus Technology Solutions
**04/2023 - 07/2023** · Ho Chi Minh City · On-site

- Implement REST APIs for authentication, two-factor authentication (2FA), and banking-related services
- Implement role-based access control (RBAC) and user authorization; design and maintain MySQL schemas
- Perform data crawling and web scraping with anti-bot considerations

---

## Projects

### 1. Stitch CRM Platform — [stitchcrm.services](https://www.stitchcrm.services/)
Multi-tenant **CRM for bespoke tailoring** serving Thailand and Hong Kong. Manages clients, customizable body measurements, order lifecycles, fabric collections, and suppliers.
- **Product:** Tailoring CRM + BI dashboard with custom multi-tenant field/section configurations and multi-language support (EN / TH / zh-HK).
- **AI Chatbot:** Real-time chat orchestrator with custom intent parsing, direct CRM queries/actions, conversational history retention, and LLM provider token usage tracking.
- **AI Insights:** Business intelligence analytics engine and reporting interface to aggregate operational metrics (orders, client retention, revenues).
- **OCR Import:** High-throughput document ingestion pipeline utilizing Google Document AI (Form Parser) + LLM parser, image preprocessing (sharpness/quality checks), field resolution matching tenant configurations, and Cloud Batch background queues.
- **Stack:** React, TypeScript, Vite, Express, Prisma, PostgreSQL, Supabase, Auth0, Stripe, Redis, GCS, Google Cloud Vision, Document AI, Cloud Batch, Docker

### 2. High-Traffic Loyalty & Gamification Platform
Enterprise loyalty system serving **350k+ active users** with lucky wheel campaigns, engagement tracking, and product redemptions.
- **Product:** Gamified reward systems, dynamic leaderboards, OTP verification flows, QR code coupon scanning, and points-to-gifts trading modules.
- **Architecture:** Split client-facing APIs and heavy async worker runtimes using NestJS, custom cron task runners, and Telegram log/notification integrations.
- **Stack:** NestJS, TypeScript, PostgreSQL, MySQL, Redis caching, Bull Queue, Docker, GitLab CI/CD

### 3. Gamified E-Commerce & Loyalty Platform
Interactive loyalty and shopping application serving **40k+ active users** featuring a custom cooking gamification engine, vouchers, and secure checkout.
- **Product:** In-app cooking mini-game loops, achievements, spin-the-wheel rewards, checkout queue controllers to mitigate concurrency spikes, and order returns/refunds tracking.
- **Architecture:** Monolithic Express core combined with Node-cron task runners, transaction-safe database pipelines via Sequelize, and multi-tenant webhook handlers.
- **Stack:** Node.js, Express, Sequelize, PostgreSQL, Redis caching, Bull Queue, Docker, GitLab CI/CD

### 4. Industrial QR Tracking & Production Sync System
High-availability QR tracking and manufacturing integration system ensuring uninterrupted production lines and seamless logistics tracking.
- **Product:** QR generation and scan tracking (supporting Zebra laser scanners and standard cameras), SAP catalog sync, batch lot tracing, and delivery order tracking.
- **Architecture:** CQRS-patterned NestJS API supporting multi-runtime execution (Node.js/Bun), resilient Google Drive API CSV import workers, and transaction-safe PostgreSQL database structures.
- **Stack:** NestJS, TypeScript, TypeORM, PostgreSQL, Redis, BullMQ, Google Drive API, Zebra Scanner SDKs, Docker, GitLab CI/CD

### 5. Pharmaceutical Distribution & Operations System
Enterprise-grade management system for the pharmaceutical sector optimizing supply chain operations and system observability.
- **Product:** Catalog management, inventory tracking, order routing, and distribution workflows.
- **Architecture:** Implemented gRPC for high-performance communication between internal services, configured distributed tracing with OpenTelemetry and Jaeger to debug bottlenecks, and optimized complex analytics query times using PostgreSQL materialized views.
- **Stack:** Node.js, gRPC, PostgreSQL, Materialized Views, OpenTelemetry, Jaeger, Docker, GitLab CI/CD

### 6. WordFight — [wordfight.online](https://wordfight.online)
Online multiplayer word game (Vietnamese / English): Nối từ, Vua Tiếng Việt, private rooms, levels, leaderboard, timed matches. **10k+ active users.** Browser-only, no install.
- **Product:** free-to-play word battles and progressive mastery levels
- **Deploy:** Cloud Run (backend) · Artifact Registry (images) · Firebase Hosting (frontend) · Cloudflare (DNS/CDN)
- **Ops:** build → registry → Cloud Run → host → edge, public production URL

### 7. Ezpic — [ezpic.one](https://ezpic.one)
Web image tools: remove background/objects/people/watermarks, enhance, compress, convert (JPG/PNG/WEBP), multi-language UI. Drag/drop and clipboard flows in the browser.
- **Product:** AI-assisted image editing for product shots, portraits, ecommerce assets
- **Deploy:** Cloud Run · Compute Engine Spot VMs · Firebase Hosting
- **Ops:** hybrid serverless containers + Spot VMs for cost-efficient heavy image processing

### 8. Smart Airport Passenger Support
Prototype smart guidance for airport passengers (team of 5): IoT hardware + software/LLM assistance for wayfinding and passenger info. Featured on VnExpress.
- **Product:** passenger-facing guidance prototype (embedded board + web software)
- **Stack:** Next.js, Python, C++, Node.js, Tinker Board R2.0, E-ra IoT, LangChain, LLMs
- **Press:** https://vnexpress.net/sinh-vien-lam-hop-thong-minh-chi-dan-hanh-khach-o-san-bay-4732578.html

### 9. Smart Drowning Rescue Bracelet
Drowning-prevention system (team of 3): edge sensing and automatic buoy deployment with supporting software.
- **Product:** detect risk and trigger rescue buoy deployment workflow
- **Stack:** CNN/TensorFlow, Arduino, Next.js, C++, Python, Node.js, Tinker Board R2.0
- **Article:** https://fit.vaa.edu.vn/Public/Science/ViewPublicRe/Khoa_Cong_Nghe_Thong_Tin_Hoc_Vien_Hang_khong_Viet_Nam/lkJHTy@986.VAA
<!-- Hidden
### 9. Cafe POS System — Team of 3
Multi-tenant point-of-sale system designed for cafe chains with real-time order processing, inventory tracking, role-based access control, and branch-level performance analytics.
- **Stack:** NestJS, Python, Next.js, React Native, Docker Swarm, GitHub Actions, Terraform, PostgreSQL Replication, Prometheus, Grafana, ELK Stack
- **Link:** https://github.com/orgs/BPC-POS/repositories

### 10. AI Music Generation Platform — Team of 4
SaaS platform enabling automated music generation and customization from textual prompts, featuring asymmetric worker queues for intensive audio model processing and public model hosting integrations.
- **Stack:** NestJS, Python, Flask, Next.js, React Native, Docker Swarm, GitHub Actions, Kafka, Stable Diffusion, S3, PG, Redis, HF
- **Link:** https://github.com/orgs/n4music/repositories
-->
---

## Education

**Vietnam Aviation Academy** | Ho Chi Minh City, Vietnam  
Information Technology | 09/2022 - 10/2025

---

## Certifications

- [Google Cloud Fundamentals: Core Infrastructure](https://www.skills.google/public_profiles/1f49a6a4-bff5-43b1-9512-105087f32a80/badges/23801352) — Google · 04/2026 · ID 23801352
- [Developing a Google SRE Culture](https://www.skills.google/public_profiles/1f49a6a4-bff5-43b1-9512-105087f32a80/badges/23801468) — Google · 04/2026 · ID 23801468
- [Claude Code in Action](https://verify.skilljar.com/c/re78ht8rutgx) — Anthropic Education · 02/2026

---

## Awards and activities

- Featured in VnExpress for the Smart Airport project (national media coverage)
- Potential Prize, IoT Innovation Contest 2024, Nguyen Tat Thanh University
- Speaker, Arduino Workshop at Youth Science Club, Vietnam Aviation Academy
- Research Assistant, Vietnam Aviation Academy — ML applications and technical publications
- Technical Member and Executive Board, Youth Science Club — workshops and project coordination
