![Awesome Event-Driven API & Webhooks Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Event-Driven-API-Webhooks/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Event-Driven-API-Webhooks?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Event-Driven API & Webhooks

> **Curated List of Top Event-Driven API Platforms, Webhook Gateways, Local Tunnels, Event Buses (CloudEvents / AsyncAPI) & Durable Workflow Engines**  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Event-Driven APIs & Webhooks**. These webhook gateways, event brokers, local tunnel utilities, and durable workflow engines handle the hard parts of real-time HTTP/event integration—delivering exponential-backoff retries, HMAC-SHA256 cryptographic signature verification, rate-limit smoothing, dead-letter queues (DLQs), payload transformations, and instant local tunnel debugging.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The broader **API Management & Event-Driven Integration market** is valued at roughly **$8.86B–$10.32B (2025–2026)** and growing at ~16% CAGR as enterprises replace fragile homegrown webhook scripts with reliable event infrastructure. The sector is **fragmented at the dedicated webhook-orchestration layer** (with specialized startups and open-source tools like Svix, Hookdeck, and Convoy) while **concentrated at the hyperscaler event-bus layer** (dominated by AWS EventBridge, Google Cloud Pub/Sub, and Azure Event Grid).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon EventBridge](https://amazon.com)** | Serverless event bus connecting SaaS partner webhooks, AWS services, and custom microservices with content-based JSON rule filtering, schema registry, and event replay. | $1.00 / 1M custom/partner events published; Pipes from $0.40 / 1M requests | 14M Scheduler invocations/mo & 5M Schema Discovery events/mo free forever (custom/partner buses billed per event) | ~$184B ARR / >$1T standalone est. valuation (AWS) |
| **[Stripe Webhooks & Event Destinations](https://stripe.com)** | Industry-benchmark API webhook delivery infrastructure featuring signed event payloads, automatic exponential retries, versioned event schemas, and direct Amazon EventBridge destinations. | $0 platform fee for webhooks/Event Destinations (included with standard 2.9% + $0.30/tx processing) | Unlimited webhook & EventBridge deliveries free forever (no separate webhook cap) | ~$50B–$70B+ valuation |
| **[Zapier](https://zapier.com)** | Ubiquitous no-code event automation platform connecting webhooks and 7,000+ SaaS applications with multi-step filters, formatters, and conditional paths. | $19.99/mo billed annually ($29.99/mo monthly) for 750 tasks/mo (Professional) | 100 tasks/mo free forever (2-step Zaps only, 15-min polling) | $5B valuation (~$310M ARR) |
| **[ngrok](https://ngrok.com)** | Developer-favorite unified ingress and webhook tunneling platform exposing local development servers to public HTTPS endpoints with traffic inspection, replay, and OAuth/webhook signature verification. | $8/mo billed annually ($10/mo monthly) for 100,000 HTTP requests & 5 GB transfer (Hobbyist) | 20,000 HTTP requests/mo, 1 GB transfer/mo, 5,000 TCP connections/mo, 3 online endpoints free forever | ~$130M–$190M+ est. valuation (~$25M–$30M+ ARR) |
| **[Pipedream](https://pipedream.com)** | Developer-first event-driven integration platform uniting instant webhook triggers, managed OAuth across 2,000+ APIs, and serverless Node.js/Python code execution. | $99/mo billed annually ($150/mo monthly) for 10,000 credits/mo & 100 external users (Startup) | Up to 10 external users & 750s daily test runtime free forever (dev/test only, no production) | ~$100M–$250M est. valuation (~$3.1M–$3.5M ARR) |
| **[Inngest Cloud](https://inngest.com)** | Event-driven durable workflow and queue platform allowing developers to build reliable multi-step background functions, fan-out reactions, and rate-limited webhook handlers in TypeScript and Python. | $99/mo (Pro) for millions of executions & higher concurrency | 50,000 executions/mo, 500,000 events/mo, 5 concurrent steps, 5 seats, 24h log retention free forever | ~$84M valuation (~$1M–$2.5M ARR) |
| **[Svix](https://svix.com)** | Enterprise-grade Webhooks-as-a-Service platform enabling SaaS companies to send reliable outbound webhooks with automatic retries, HMAC signatures, an embeddable customer consumer portal, and delivery logs. | $20/mo (Basic) with 99.9% SLA & pay-as-you-go overages | 50,000 messages/mo, 50 messages/sec, 7-day payload retention free forever | ~$52M+ implied valuation (~$3.4M–$5M ARR) |
| **[Hookdeck](https://hookdeck.com)** | Event gateway and asynchronous message queue for incoming and outgoing webhooks offering rate-limit throttling, payload filtering/transformations, automatic retries, and dead-letter recovery. | $39/mo (Team) + metered usage (~$3.00 per 100k events) | 10,000 events/mo free forever (Event Gateway); 50,000 events/mo free forever (Outpost) | ~$2.4M seed / ~$278K–$880K est. ARR |
| **[Webhook.site](https://webhook.site)** | Instant cloud HTTP request inspector, email catcher, and custom webhook workflow builder for testing, transforming, and forwarding payloads in real time. | $9/mo ($90/yr) for 1 permanent URL, 20 temp URLs & 1,000 request history (Basic) | 50 requests per temporary URL, 7-day data expiry free forever | ~$1M est. valuation (~$240K ARR) |
| **[Convoy Cloud](https://getconvoy.io)** | Cloud-native webhooks gateway engineered for high-volume bidirectional webhook ingestion and fan-out delivery with static egress IPs, circuit breaking, and role-based portal access. | $99/mo (Pro, up to 25 events/sec) | 14-day free trial on Convoy Cloud (no permanent cloud free tier; self-hosted Community Edition is free forever) | ~$973K seed funding (private/undisclosed ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** <a href="https://github.com/n8n-io/n8n/stargazers"><img src="https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white" alt="n8n stars"/></a>  
  Self-hostable visual workflow automation platform offering instant webhook triggers, payload transformations, conditional routing, and 400+ pre-built SaaS API integrations.

- **[frp (`fatedier/frp`)](https://github.com/fatedier/frp)** <a href="https://github.com/fatedier/frp/stargazers"><img src="https://img.shields.io/github/stars/fatedier/frp?style=social&color=white" alt="frp stars"/></a>  
  Fast reverse proxy written in Go for exposing local webhook receivers behind NAT or firewalls to public HTTPS endpoints.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** <a href="https://github.com/apache/kafka/stargazers"><img src="https://img.shields.io/github/stars/apache/kafka?style=social&color=white" alt="Apache Kafka stars"/></a>  
  Foundational open-source distributed event streaming platform powering high-throughput internal event buses behind external webhook gateways.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** <a href="https://github.com/kestra-io/kestra/stargazers"><img src="https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white" alt="Kestra stars"/></a>  
  Declarative, event-driven open-source orchestration platform using YAML workflows to react to incoming webhooks, Kafka/NATS messages, and file arrivals with full execution observability.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** <a href="https://github.com/valkey-io/valkey/stargazers"><img src="https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white" alt="Valkey stars"/></a>  
  Battle-tested open-source in-memory datastore powering distributed webhook queues, rate limiters, and idempotency caches.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** <a href="https://github.com/activepieces/activepieces/stargazers"><img src="https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white" alt="Activepieces stars"/></a>  
  Open-source, TypeScript-based no-code/low-code automation platform with instant webhook triggers and extensible pieces.

- **[Dapr (`dapr/dapr`)](https://github.com/dapr/dapr)** <a href="https://github.com/dapr/dapr/stargazers"><img src="https://img.shields.io/github/stars/dapr/dapr?style=social&color=white" alt="Dapr stars"/></a>  
  Portable, event-driven distributed application runtime providing pub/sub messaging, CloudEvents support, and resilient service-to-service invocation.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** <a href="https://github.com/temporalio/temporal/stargazers"><img src="https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white" alt="Temporal stars"/></a>  
  Durable execution platform for building fault-tolerant, long-running event-driven workflows, retries, and webhook-triggered sagas.

- **[Pangolin (`fosrl/pangolin`)](https://github.com/fosrl/pangolin)** <a href="https://github.com/fosrl/pangolin/stargazers"><img src="https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white" alt="Pangolin stars"/></a>  
  Self-hosted tunneled reverse-proxy manager exposing private webhook receivers securely over HTTPS without opening firewall ports.

- **[localtunnel (`localtunnel/localtunnel`)](https://github.com/localtunnel/localtunnel)** <a href="https://github.com/localtunnel/localtunnel/stargazers"><img src="https://img.shields.io/github/stars/localtunnel/localtunnel?style=social&color=white" alt="localtunnel stars"/></a>  
  Simple, popular open-source Node.js tunneling client giving local web servers a public HTTPS URL in one command for instant Stripe/GitHub webhook testing.

- **[NATS (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** <a href="https://github.com/nats-io/nats-server/stargazers"><img src="https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white" alt="NATS stars"/></a>  
  High-performance, cloud-native distributed messaging system with JetStream persistence for real-time event fan-out and microservice pub/sub.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** <a href="https://github.com/windmill-labs/windmill/stargazers"><img src="https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white" alt="Windmill stars"/></a>  
  Open-source developer platform and workflow engine turning scripts into auto-generated UIs, webhooks, and scheduled event pipelines.

- **[Cloudflare `cloudflared` (`cloudflare/cloudflared`)](https://github.com/cloudflare/cloudflared)** <a href="https://github.com/cloudflare/cloudflared/stargazers"><img src="https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white" alt="cloudflared stars"/></a>  
  Outbound-only tunnel daemon connecting local or private webhook endpoints to Cloudflare's global edge network over HTTPS.

- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com/triggerdotdev/trigger.dev)** <a href="https://github.com/triggerdotdev/trigger.dev/stargazers"><img src="https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white" alt="Trigger.dev stars"/></a>  
  Modern open-source background jobs and event-driven workflow framework for TypeScript featuring zero-timeout durable tasks, concurrency queues, real-time streaming runs, and webhook triggers.

- **[Webhook (`adnanh/webhook`)](https://github.com/adnanh/webhook)** <a href="https://github.com/adnanh/webhook/stargazers"><img src="https://img.shields.io/github/stars/adnanh/webhook?style=social&color=white" alt="adnanh/webhook stars"/></a>  
  Lightweight, zero-dependency open-source incoming webhook server written in Go that creates HTTP endpoints to verify HMAC signatures/headers and trigger shell scripts or automation hooks.

- **[bore (`ekzhang/bore`)](https://github.com/ekzhang/bore)** <a href="https://github.com/ekzhang/bore/stargazers"><img src="https://img.shields.io/github/stars/ekzhang/bore?style=social&color=white" alt="bore stars"/></a>  
  Minimalist, ultra-fast open-source TCP tunneling tool written in Rust (self-hosted ngrok alternative) for forwarding public webhook traffic to localhost during development.

- **[BullMQ (`taskforcesh/bullmq`)](https://github.com/taskforcesh/bullmq)** <a href="https://github.com/taskforcesh/bullmq/stargazers"><img src="https://img.shields.io/github/stars/taskforcesh/bullmq?style=social&color=white" alt="BullMQ stars"/></a>  
  Node.js distributed queue engine implementing exponential backoff retries, rate-limited delivery workers, and dead-letter queues for custom webhook systems.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** <a href="https://github.com/redpanda-data/connect/stargazers"><img src="https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white" alt="Redpanda Connect stars"/></a>  
  Ultra-fast, single-binary open-source stream processor written in Go bridging incoming HTTP webhooks to Kafka, NATS, SQS, PostgreSQL, and S3 with stateless Bloblang mappings.

- **[Webhook.site Open-Source (`webhooksite/webhook.site`)](https://github.com/webhooksite/webhook.site)** <a href="https://github.com/webhooksite/webhook.site/stargazers"><img src="https://img.shields.io/github/stars/webhooksite/webhook.site?style=social&color=white" alt="Webhook.site OSS stars"/></a>  
  Self-hosted open-source edition of Webhook.site built with Laravel and Angular for inspecting, debugging, and scripting responses to incoming HTTP webhooks privately.

- **[Inngest (`inngest/inngest`)](https://github.com/inngest/inngest)** <a href="https://github.com/inngest/inngest/stargazers"><img src="https://img.shields.io/github/stars/inngest/inngest?style=social&color=white" alt="Inngest stars"/></a>  
  Open-source event-driven durable execution engine and local dev server empowering developers to write fault-tolerant, step-by-step event consumers, cron jobs, and fan-out workflows over HTTP.

- **[CloudEvents (`cloudevents/spec`)](https://github.com/cloudevents/spec)** <a href="https://github.com/cloudevents/spec/stargazers"><img src="https://img.shields.io/github/stars/cloudevents/spec?style=social&color=white" alt="CloudEvents stars"/></a>  
  CNCF graduated open specification and multi-language SDK ecosystem standardizing event metadata envelopes across HTTP webhooks, Kafka, NATS, MQTT, and serverless runtimes.

- **[AsyncAPI (`asyncapi/spec`)](https://github.com/asyncapi/spec)** <a href="https://github.com/asyncapi/spec/stargazers"><img src="https://img.shields.io/github/stars/asyncapi/spec?style=social&color=white" alt="AsyncAPI stars"/></a>  
  Linux Foundation open-source specification (the "OpenAPI for Event-Driven Architectures") for documenting, validating, and generating code for webhooks, Kafka topics, WebSockets, and AMQP brokers.

- **[Svix Open-Source (`svix/svix-webhooks`)](https://github.com/svix/svix-webhooks)** <a href="https://github.com/svix/svix-webhooks/stargazers"><img src="https://img.shields.io/github/stars/svix/svix-webhooks?style=social&color=white" alt="Svix stars"/></a>  
  Flagship open-source outbound webhook service written in Rust enabling engineering teams to self-host reliable webhook fan-out, cryptographic signing, exponential retries, and delivery logs.

- **[Convoy (`frain-dev/convoy`)](https://github.com/frain-dev/convoy)** <a href="https://github.com/frain-dev/convoy/stargazers"><img src="https://img.shields.io/github/stars/frain-dev/convoy?style=social&color=white" alt="Convoy stars"/></a>  
  High-performance open-source bidirectional webhooks gateway written in Go handling both incoming webhook ingestion (from Stripe, Shopify, GitHub) and outgoing customer webhook delivery at scale.

- **[Standard Webhooks (`standard-webhooks/standard-webhooks`)](https://github.com/standard-webhooks/standard-webhooks)** <a href="https://github.com/standard-webhooks/standard-webhooks/stargazers"><img src="https://img.shields.io/github/stars/standard-webhooks/standard-webhooks?style=social&color=white" alt="Standard Webhooks stars"/></a>  
  Community-driven open-source specification and multi-language SDKs (TypeScript, Python, Go, Rust, Java, Ruby, PHP, C#) standardizing webhook payload envelopes, timestamps, and HMAC signatures.

- **[Knative Eventing (`knative/eventing`)](https://github.com/knative/eventing)** <a href="https://github.com/knative/eventing/stargazers"><img src="https://img.shields.io/github/stars/knative/eventing?style=social&color=white" alt="Knative Eventing stars"/></a>  
  CNCF open-source Kubernetes-native event routing framework connecting CloudEvents sources, Brokers, Triggers, and dead-letter sinks to autoscaling HTTP services.

- **[Hook0 (`hook0/hook0`)](https://github.com/hook0/hook0)** <a href="https://github.com/hook0/hook0/stargazers"><img src="https://img.shields.io/github/stars/hook0/hook0?style=social&color=white" alt="Hook0 stars"/></a>  
  Open-source, self-hostable Webhooks-as-a-Service (WaaS) platform written in Rust providing multi-tenant subscription management, HMAC signing, automatic retries, and a React management UI.

- **[Outpost (`hookdeck/outpost`)](https://github.com/hookdeck/outpost)** <a href="https://github.com/hookdeck/outpost/stargazers"><img src="https://img.shields.io/github/stars/hookdeck/outpost?style=social&color=white" alt="Outpost stars"/></a>  
  Modern open-source outbound event and webhook delivery infrastructure built by Hookdeck supporting multi-destination fan-out (Webhooks, AWS SQS, RabbitMQ, GCP Pub/Sub), retries, and customer portals.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update an entry in alphabetical/metric order with a concise, factual description and official link.
3. Open a Pull Request!

---

## 💖 Support

Thank you for exploring **Awesome Event-Driven API & Webhooks**! 🙏 If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your engineering team or community

[![Buy Me a Coffee / Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Event-Driven-API-Webhooks&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Event-Driven-API-Webhooks&type=date&legend=top-left)
