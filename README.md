![Awesome Data API Gateway Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-API-Gateway/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data API Gateway

> **Curated List of Top SaaS Data API Gateways & Open-Source GitHub Projects**  
> *Cloud API Gateways • Instant Database-to-REST/GraphQL APIs • GraphQL Federation Supergraphs • Semantic Metrics APIs • Edge Traffic Governance*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS platforms** and **open-source GitHub projects** for **Data API Gateways**. These tools expose relational databases (PostgreSQL, MySQL, SQL Server), document stores (MongoDB), analytical data warehouses (Snowflake, BigQuery, ClickHouse, DuckDB), and microservices as secure, governed **REST, GraphQL, gRPC, and OData APIs**—handling authentication, fine-grained row/column RBAC, rate limiting, caching, schema federation, and API analytics without manual boilerplate backends.

**Keywords:** Data API Gateway, API Management, Database to REST API, Database to GraphQL, GraphQL Federation, Semantic Layer API, Cloud API Gateway, Open Source API Gateway, Edge Traffic Governance.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The global API Gateway and API Management market is valued at **$10.3B–$10.9B in 2026** (up from ~$8.2B–$9.5B in 2025), growing at a **15%–22% CAGR** toward $22B–$39B+ by the early 2030s, driven by cloud-native microservices, AI/LLM data access, and open-banking/data-governance mandates.
- **Market Structure (Hybrid Concentration):** The enterprise control-plane layer is **moderately concentrated** among hyperscalers and enterprise incumbents (AWS, Microsoft Azure, Google Cloud Apigee, Salesforce MuleSoft), while the runtime gateway, GraphQL federation, and developer-first open-source layer is **highly fragmented and fiercely competitive** (Kong, Hasura, Supabase, Apache APISIX, Tyk, Gravitee, Traefik).

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Market Cap / Valuation / Annual Revenue, descending).*

| Platform | Description | Company Size (Valuation / Revenue) | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure API Management](https://microsoft.com)** | Hybrid and multi-cloud API gateway and developer portal uniting Azure data services, OpenAI endpoints, policy-based transformations, and Entra ID governance. | **~$3T+ Market Cap** (~$245B+ annual revenue; Microsoft) | Starts at ~$48/mo (Developer tier) or pay-as-you-go (Consumption tier) | Free forever (Consumption tier): First 1M requests/mo free per Azure subscription (no VNet, no built-in cache, no SLA) |
| **[Google Cloud Apigee](https://google.com)** | Enterprise full-lifecycle API management platform offering advanced traffic shaping, monetization, OAuth/JWT security policies, and deep analytics across hybrid clouds. | **~$2T+ Market Cap** (~$350B+ annual revenue; Alphabet) | Starts at ~$365/mo per region (Base Environment) + $20 per 1M Standard API calls | 60-day free trial evaluation organization (auto-deleted after 60 days; non-production only; GCP network egress charges may still apply) |
| **[AWS API Gateway](https://amazon.com)** | Fully managed serverless REST, HTTP, and WebSocket API gateway integrating seamlessly with AWS Lambda, DynamoDB, IAM, and Amazon Cognito at massive scale. | **~$2T+ Market Cap** (~$600B+ annual revenue; Amazon) | Starts at $1.00 per 1M HTTP API requests ($3.50/1M for REST APIs) | 12-month free tier: 1M HTTP API calls/mo, 1M REST API calls/mo, and 1M WebSocket messages + 750,000 connection minutes/mo |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise integration and API management suite connecting legacy ERPs, databases, and SaaS applications into reusable, governed API-led data networks. | **~$250B+ Market Cap** (~$38B+ annual revenue; Salesforce) | Starts at $2,000/mo billed annually ($24,000/yr minimum) | 30-day free trial (full core Anypoint Platform access, no credit card required) |
| **[MongoDB Atlas API & App Services](https://mongodb.com)** | Managed cloud data access layer exposing MongoDB collections and federated data stores via secure HTTPS endpoints, GraphQL, and fine-grained document rules. | **~$20B+ Market Cap** (~$2B+ annual revenue; MongoDB) | Starts at ~$8–$30/mo (Flex tier) or $0.08/hr (~$55+/mo for M10 Dedicated) | Free forever (M0 tier): 512 MB storage, shared RAM/vCPU, 500 max connections, 100 ops/sec, 10 GB/period transfer, paused after 30 days of inactivity |
| **[Kong Konnect](https://konghq.com)** | Unified cloud-native API management and AI/data gateway platform featuring declarative GitOps configuration, low-latency routing, rate limiting, and enterprise developer portals. | **$2B Valuation** (~$150M–$190M+ ARR) | Starts at $0 (Konnect Plus pay-as-you-go; baseline 1M requests/mo) | 30-day free trial (up to 1M requests/mo, 5 serverless gateways, 2 hybrid gateways, 30-day analytics retention) |
| **[Hasura Data Delivery Network (DDN)](https://hasura.io)** | Managed distributed GraphQL and semantic data API platform unifying disparate databases, warehouses, and domain subgraphs into a low-latency federated supergraph. | **$1B Valuation** (~$25M–$40M+ ARR) | Starts at ~$5/active model/mo (Base plan) | Free developer tier (single developer, limited active models and 15-minute observability retention) |
| **[Gravitee Cloud](https://gravitee.io)** | Event-native API management platform governing synchronous REST/GraphQL APIs alongside asynchronous Kafka, MQTT, and WebSocket data streams. | **~$250M–$500M Valuation** (~$22M ARR) | Starts at $2,500/mo (Planet plan: 1 prod + 1 non-prod gateway or 50M requests/mo) | 14-day free trial (full cloud/enterprise APIM features, no credit card required) |
| **[Tyk Cloud](https://tyk.io)** | Cloud-native API management platform built on Go supporting REST, GraphQL Federation (Universal Data Graph), gRPC, and zero-trust security policies. | **~£112M (~$140M) Valuation** (~$16.8M annual revenue) | Starts at ~$600/mo (historical entry cloud package; current plans via quote) | 48-hour free trial on Tyk Cloud (full SaaS access, no hard usage limits) or 14-day self-managed trial |
| **[DreamFactory (Commercial / Managed Cloud)](https://dreamfactory.com)** | Automated REST API generation platform turning SQL/NoSQL databases, file stores, and SOAP services into documented, RBAC-protected REST APIs in minutes. | **Bootstrapped / Private** (~$2.7M–$6M annual revenue) | Starts at $1,500/mo billed annually (DF Linux Lite, 1 connector) | 30-day free trial (fully unlocked Docker on-prem/offline) + free forever Apache-2.0 Open Source edition (basic connectors, community support) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Supabase](https://github.com/supabase/supabase)** <a href="https://github.com/supabase/supabase/stargazers"><img src="https://img.shields.io/github/stars/supabase/supabase?style=social&color=white" alt="Stars"/></a>  
  Open-source Firebase alternative combining PostgreSQL, PostgREST instant data APIs, Kong API Gateway, Realtime WebSockets, and row-level security out of the box.

- **[Traefik Proxy](https://github.com/traefik/traefik)** <a href="https://github.com/traefik/traefik/stargazers"><img src="https://img.shields.io/github/stars/traefik/traefik?style=social&color=white" alt="Stars"/></a>  
  Cloud-native application proxy and API gateway that automatically discovers services, routes HTTP/gRPC/TCP traffic, and manages TLS certificates dynamically.

- **[Kong Gateway (OSS)](https://github.com/Kong/kong)** <a href="https://github.com/Kong/kong/stargazers"><img src="https://img.shields.io/github/stars/Kong/kong?style=social&color=white" alt="Stars"/></a>  
  The world's most popular cloud-native, platform-agnostic API gateway built on NGINX/OpenResty with an extensive plugin ecosystem for auth, rate-limiting, and observability.

- **[Directus](https://github.com/directus/directus)** <a href="https://github.com/directus/directus/stargazers"><img src="https://img.shields.io/github/stars/directus/directus?style=social&color=white" alt="Stars"/></a>  
  Real-time data platform and headless CMS that wraps any SQL database with instant REST and GraphQL APIs, granular permissions, webhooks, and a no-code data studio.

- **[Hasura GraphQL Engine](https://github.com/hasura/graphql-engine)** <a href="https://github.com/hasura/graphql-engine/stargazers"><img src="https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white" alt="Stars"/></a>  
  Blazing-fast open-source GraphQL and REST API engine connecting PostgreSQL, SQL Server, BigQuery, and remote schemas with declarative row- and column-level permissions.

- **[PostgREST](https://github.com/PostgREST/postgrest)** <a href="https://github.com/PostgREST/postgrest/stargazers"><img src="https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white" alt="Stars"/></a>  
  Standalone open-source web server written in Haskell that turns any PostgreSQL database directly into a clean, standards-compliant RESTful API with JWT/RBAC security.

- **[Cube Core](https://github.com/cube-js/cube)** <a href="https://github.com/cube-js/cube/stargazers"><img src="https://img.shields.io/github/stars/cube-js/cube?style=social&color=white" alt="Stars"/></a>  
  Open-source semantic layer and analytical Data API gateway exposing data warehouses (Snowflake, BigQuery, DuckDB, ClickHouse) via REST, GraphQL, and SQL APIs with pre-aggregations.

- **[Apache APISIX](https://github.com/apache/apisix)** <a href="https://github.com/apache/apisix/stargazers"><img src="https://img.shields.io/github/stars/apache/apisix?style=social&color=white" alt="Stars"/></a>  
  Dynamic, real-time, high-performance CNCF API gateway built on NGINX and etcd featuring hot-reloading plugins, gRPC transcoding, GraphQL routing, and AI proxy capabilities.

- **[Datasette](https://github.com/simonw/datasette)** <a href="https://github.com/simonw/datasette/stargazers"><img src="https://img.shields.io/github/stars/simonw/datasette?style=social&color=white" alt="Stars"/></a>  
  Open-source multi-tool for exploring and publishing data, instantly turning SQLite databases into interactive JSON/CSV Data APIs with plugin extensibility.

- **[Tyk Gateway](https://github.com/tyktechnologies/tyk)** <a href="https://github.com/tyktechnologies/tyk/stargazers"><img src="https://img.shields.io/github/stars/tyktechnologies/tyk?style=social&color=white" alt="Stars"/></a>  
  Lightweight, open-source Go-based API gateway supporting REST, GraphQL, gRPC, rate limiting, and zero-trust authentication without external dependencies.

- **[GraphQL Mesh (The Guild)](https://github.com/ardatan/graphql-mesh)** <a href="https://github.com/ardatan/graphql-mesh/stargazers"><img src="https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white" alt="Stars"/></a>  
  Versatile open-source API and data federation gateway converting OpenAPI/Swagger, gRPC, SOAP, PostgreSQL, MongoDB, and OData sources into a unified GraphQL supergraph.

- **[Envoy Gateway](https://github.com/envoyproxy/gateway)** <a href="https://github.com/envoyproxy/gateway/stargazers"><img src="https://img.shields.io/github/stars/envoyproxy/gateway?style=social&color=white" alt="Stars"/></a>  
  CNCF project providing an expressive, Kubernetes Gateway API-compliant control plane for managing Envoy Proxy as a high-performance edge and data API gateway.

- **[KrakenD](https://github.com/krakend/krakend-ce)** <a href="https://github.com/krakend/krakend-ce/stargazers"><img src="https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white" alt="Stars"/></a>  
  Stateless, ultra-fast open-source API gateway written in Go designed for API aggregation, transformation, and backend-for-frontend (BFF) data composition.

- **[WunderGraph Cosmo](https://github.com/wundergraph/cosmo)** <a href="https://github.com/wundergraph/cosmo/stargazers"><img src="https://img.shields.io/github/stars/wundergraph/cosmo?style=social&color=white" alt="Stars"/></a>  
  Full-lifecycle open-source GraphQL Federation and API management platform featuring a high-speed Go router, schema registry, and distributed OpenTelemetry tracing.

- **[Apollo Router](https://github.com/apollographql/router)** <a href="https://github.com/apollographql/router/stargazers"><img src="https://img.shields.io/github/stars/apollographql/router?style=social&color=white" alt="Stars"/></a>  
  High-performance, Rust-based GraphQL Federation supergraph runtime engineered for low-latency query planning, subgraph routing, and enterprise telemetry.

- **[Gravitee API Management](https://github.com/gravitee-io/gravitee-api-management)** <a href="https://github.com/gravitee-io/gravitee-api-management/stargazers"><img src="https://img.shields.io/github/stars/gravitee-io/gravitee-api-management?style=social&color=white" alt="Stars"/></a>  
  Open-source, event-native API management platform supporting synchronous REST/GraphQL APIs alongside asynchronous Kafka, MQTT, and WebSocket streams.

- **[Gloo Edge (Solo.io)](https://github.com/solo-io/gloo)** <a href="https://github.com/solo-io/gloo/stargazers"><img src="https://img.shields.io/github/stars/solo-io/gloo?style=social&color=white" alt="Stars"/></a>  
  Feature-rich Kubernetes-native API gateway and ingress controller built on Envoy Proxy supporting function-level routing, gRPC-to-REST transcoding, and WAF security.

### 🧩 Additional Strong Open-Source Options

- **[OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator)** and **[Scalar](https://github.com/scalar/scalar)** for generating interactive Data API documentation portals and typed client SDKs.
- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** and **[OpenFGA](https://github.com/openfga/openfga)** for fine-grained, relationship-based authorization (ReBAC) at the API gateway layer.
- **[Redis](https://github.com/redis/redis)** and **[Valkey](https://github.com/valkey-io/valkey)** for distributed API rate-limiting counters, semantic query caching, and token buckets.
- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** for capturing distributed API latency, error rates, and upstream database query spans.
- Many community **DuckDB / ClickHouse + FastAPI** lightweight analytical API wrappers for serving sub-second OLAP queries over HTTP.

**🏗️ Frameworks for building custom systems:** Combine **Kong Gateway / Apache APISIX** (edge rate-limiting, auth & traffic governance), **Hasura / PostgREST / Directus** (instant database-to-GraphQL/REST APIs), **GraphQL Mesh / WunderGraph Cosmo** (multi-source federation), **Cube Core** (analytical metrics API), and **Valkey** (query caching) for a sovereign Data API Gateway stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a Pull Request with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-API-Gateway&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-API-Gateway&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Data-API-Gateway**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your engineering, data, and platform teams
- ☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
