# Awesome-Data-API-Gateway

## Top Data API Gateway Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud API Gateways, Instant Database-to-REST/GraphQL APIs, GraphQL Federation Supergraphs, Semantic Metrics APIs & Edge Traffic Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data API Gateways**. These tools expose relational databases, document stores, analytical data warehouses, and microservices as secure, governed REST, GraphQL, gRPC, and OData APIs—handling authentication, fine-grained row/column RBAC, rate limiting, caching, schema federation, and API analytics without manual boilerplate backends.



**Examples** include MongoDB Atlas Data API / API Gateway, Kong Konnect, Google Apigee, Tyk, Gravitee, MuleSoft Anypoint, AWS API Gateway, Azure API Management, Hasura, and GraphQL Mesh (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for instant Database-to-REST/GraphQL gateways (`Hasura`, `PostgREST`, `Directus`, `Supabase`), GraphQL & API federation routers (`GraphQL Mesh`, `WunderGraph Cosmo`, `Apollo Router`), high-throughput cloud-native API gateways (`Kong Gateway`, `Apache APISIX`, `Tyk Gateway`, `KrakenD`, `Gravitee`, `Envoy Gateway`), and semantic data & BI API layers (`Cube Core`, `Datasette`) — ideal for backend engineers, data architects, and platform teams building sovereign data access layers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Kong Konnect](https://konghq.com)** | Unified cloud-native API management and AI/data gateway platform featuring declarative GitOps configuration, low-latency routing, rate limiting, and enterprise developer portals. | Starts at $0 (Konnect Plus pay-as-you-go; baseline 1M requests/mo) | 30-day free trial (up to 1M requests/mo, 5 serverless gateways, 2 hybrid gateways, 30-day analytics retention) |
| **[Google Cloud Apigee](https://google.com)** | Enterprise full-lifecycle API management platform offering advanced traffic shaping, monetization, OAuth/JWT security policies, and deep analytics across hybrid clouds. | Starts at ~$365/mo per region (Base Environment) + $20 per 1M Standard API calls | 60-day free trial evaluation organization (auto-deleted after 60 days; non-production only; GCP network egress charges may still apply) |
| **[AWS API Gateway](https://amazon.com)** | Fully managed serverless REST, HTTP, and WebSocket API gateway integrating seamlessly with AWS Lambda, DynamoDB, IAM, and Amazon Cognito at massive scale. | Starts at $1.00 per 1M HTTP API requests ($3.50/1M for REST APIs) | 12-month free tier: 1M HTTP API calls/mo, 1M REST API calls/mo, and 1M WebSocket messages + 750,000 connection minutes/mo |
| **[Azure API Management](https://microsoft.com)** | Hybrid and multi-cloud API gateway and developer portal uniting Azure data services, OpenAI endpoints, policy-based transformations, and Entra ID governance. | Starts at ~$48/mo (Developer tier) or pay-as-you-go (Consumption tier) | Free forever (Consumption tier): First 1M requests/mo free per Azure subscription (no VNet, no built-in cache, no SLA) |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise integration and API management suite connecting legacy ERPs, databases, and SaaS applications into reusable, governed API-led data networks. | Starts at $2,000/mo billed annually ($24,000/yr minimum) | 30-day free trial (full core Anypoint Platform access, no credit card required) |
| **[Hasura Data Delivery Network (DDN)](https://hasura.io)** | Managed distributed GraphQL and semantic data API platform unifying disparate databases, warehouses, and domain subgraphs into a low-latency federated supergraph. | Starts at ~$5/active model/mo (Base plan) | Free developer tier (single developer, limited active models and 15-minute observability retention) |
| **[Tyk Cloud](https://tyk.io)** | Cloud-native API management platform built on Go supporting REST, GraphQL Federation (Universal Data Graph), gRPC, and zero-trust security policies. | Starts at ~$600/mo (historical entry cloud package; current plans via quote) | 48-hour free trial on Tyk Cloud (full SaaS access, no hard usage limits) or 14-day self-managed trial |
| **[Gravitee Cloud](https://gravitee.io)** | Event-native API management platform governing synchronous REST/GraphQL APIs alongside asynchronous Kafka, MQTT, and WebSocket data streams. | Starts at $2,500/mo (Planet plan: 1 prod + 1 non-prod gateway or 50M requests/mo) | 14-day free trial (full cloud/enterprise APIM features, no credit card required) |
| **[MongoDB Atlas API & App Services](https://mongodb.com)** | Managed cloud data access layer exposing MongoDB collections and federated data stores via secure HTTPS endpoints, GraphQL, and fine-grained document rules. | Starts at ~$8–$30/mo (Flex tier) or $0.08/hr (~$55+/mo for M10 Dedicated) | Free forever (M0 tier): 512 MB storage, shared RAM/vCPU, 500 max connections, 100 ops/sec, 10 GB/period transfer, paused after 30 days of inactivity |
| **[DreamFactory (Commercial / Managed Cloud)](https://dreamfactory.com)** | Automated REST API generation platform turning SQL/NoSQL databases, file stores, and SOAP services into documented, RBAC-protected REST APIs in minutes. | Starts at $1,500/mo billed annually (DF Linux Lite, 1 connector) | 30-day free trial (fully unlocked Docker on-prem/offline) + free forever Apache-2.0 Open Source edition (basic connectors, community support) |



## Open-Source GitHub Projects



- **[Hasura GraphQL Engine](https://github.com)**  

  Blazing-fast open-source GraphQL and REST API engine connecting PostgreSQL, SQL Server, BigQuery, and remote schemas with declarative row- and column-level permissions.



- **[Kong Gateway (OSS)](https://github.com)**  

  The world's most popular cloud-native, platform-agnostic API gateway built on NGINX/OpenResty with an extensive plugin ecosystem for auth, rate-limiting, and observability.



- **[PostgREST](https://github.com)**  

  Standalone open-source web server written in Haskell that turns any PostgreSQL database directly into a clean, standards-compliant RESTful API with JWT/RBAC security.



- **[Apache APISIX](https://github.com)**  

  Dynamic, real-time, high-performance CNCF API gateway built on NGINX and etcd featuring hot-reloading plugins, gRPC transcoding, GraphQL routing, and AI proxy capabilities.



- **[Directus](https://github.com)**  

  Real-time data platform and headless CMS that wraps any SQL database with instant REST and GraphQL APIs, granular permissions, webhooks, and a no-code data studio.



- **[GraphQL Mesh (The Guild)](https://github.com)**  

  Versatile open-source API and data federation gateway converting OpenAPI/Swagger, gRPC, SOAP, PostgreSQL, MongoDB, and OData sources into a unified GraphQL supergraph.



- **[WunderGraph Cosmo](https://github.com)**  

  Full-lifecycle open-source GraphQL Federation and API management platform featuring a high-speed Go router, schema registry, and distributed OpenTelemetry tracing.



- **[Apollo Router](https://github.com)**  

  High-throughput, memory-safe GraphQL Federation gateway written in Rust for unifying distributed domain subgraphs and underlying data APIs.



- **[Tyk Gateway (Open Source)](https://github.com)**  

  All-in-one open-source API gateway written in Go featuring a built-in Universal Data Graph (GraphQL federation), OAuth2/OIDC authentication, and quota management.



- **[KrakenD](https://github.com)**  

  Ultra-high-performance, stateless API gateway written in Go designed specifically for Backend-for-Frontend (BFF) aggregation, filtering, and transforming multiple data APIs.



- **[Gravitee API Management (OSS)](https://github.com)**  

  Flexible open-source API gateway and developer portal supporting REST, GraphQL, WebSockets, and event-driven Kafka/MQTT data streaming policies.



- **[Cube (Cube Core)](https://github.com)**  

  Open-source universal semantic layer and Data API gateway sitting atop cloud warehouses (Snowflake, BigQuery, ClickHouse, DuckDB) to serve governed SQL, REST, and GraphQL endpoints.



- **[Datasette](https://github.com)**  

  Open-source multi-tool written in Python for exploring and publishing SQLite and Parquet datasets as instant, interactive web UIs and read-only JSON/CSV APIs.



- **[Envoy Gateway](https://github.com)** & **[Traefik](https://github.com)**  

  Cloud-native Kubernetes Gateway API and edge ingress routers providing mTLS, JWT validation, rate limiting, and dynamic service discovery for data microservices.



- **[StepZen / Tailcall](https://github.com)**  

  High-performance open-source GraphQL runtime written in Rust that compiles declarative GraphQL schemas into optimized, batched upstream REST/gRPC data calls.



- **[Gloo Edge (Solo.io)](https://github.com)**  

  Feature-rich Kubernetes-native API gateway and ingress controller built on Envoy Proxy supporting function-level routing, gRPC-to-REST transcoding, and WAF security.



- **[Supabase (PostgREST + Kong + GoTrue Stack)](https://github.com)**  

  Open-source Firebase alternative combining PostgreSQL, PostgREST instant data APIs, Kong API Gateway, Realtime WebSockets, and row-level security out of the box.



### Additional Strong Open-Source Options



- **[OpenAPI Generator](https://github.com)** and **[Scalar](https://github.com)** for generating interactive Data API documentation portals and typed client SDKs.

- **[Open Policy Agent (OPA)](https://github.com)** and **[OpenFGA](https://github.com)** for fine-grained, relationship-based authorization (ReBAC) at the API gateway layer.

- **[Redis](https://github.com)** and **[Valkey](https://github.com)** for distributed API rate-limiting counters, semantic query caching, and token buckets.

- **[OpenTelemetry Collector](https://github.com)** for capturing distributed API latency, error rates, and upstream database query spans.

- Many community **DuckDB / ClickHouse + FastAPI** lightweight analytical API wrappers for serving sub-second OLAP queries over HTTP.



**Frameworks for building custom systems**: Combine **Kong Gateway / Apache APISIX** (edge rate-limiting, auth & traffic governance), **Hasura / PostgREST / Directus** (instant database-to-GraphQL/REST APIs), **GraphQL Mesh / WunderGraph Cosmo** (multi-source federation), **Cube Core** (analytical metrics API), and **Valkey** (query caching) for a sovereign Data API Gateway stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
