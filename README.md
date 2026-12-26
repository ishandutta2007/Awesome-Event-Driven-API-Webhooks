# Awesome-Event-Driven-API-Webhooks

## Top Event-Driven API & Webhooks Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Outbound Webhook Delivery Gateways, Inbound Webhook Ingestion & Fan-Out Brokers, Standard Webhooks & HMAC Signing, Local Webhook Tunnels, Event Buses (CloudEvents/AsyncAPI) & Durable Event Workflows*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Event-Driven APIs & Webhooks**. These webhook gateways, event brokers, local tunnel utilities, and durable workflow engines handle the hard parts of real-time HTTP/event integration—delivering exponential-backoff retries, HMAC-SHA256 cryptographic signature verification, rate-limit smoothing, dead-letter queues (DLQs), payload transformations, and instant local tunnel debugging.



**Examples** include Stripe Webhooks, Svix, Hookdeck, Convoy Cloud, Webhook.site, Pipedream, Zapier, Inngest Cloud, Amazon EventBridge, and ngrok (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, dedicated outbound/inbound webhook gateways (Svix, Convoy, Hook0, Outpost), local webhook debugging & tunneling tools (Webhook.site OSS, RequestBin, localtunnel, bore, frp, Pangolin), event-driven workflow & durable step engines (Inngest, Trigger.dev, n8n, Activepieces, Kestra), and CloudEvents/AsyncAPI/Kafka/NATS event buses — ideal for API platform engineers, backend architects, DevRel teams, and SaaS founders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Svix Open-Source (`svix/svix-webhooks`)](https://github.com)**  

  Flagship open-source outbound webhook service written in Rust enabling engineering teams to self-host reliable webhook fan-out, cryptographic signing, exponential retries, and delivery logs.



- **[Convoy (`frain-dev/convoy`)](https://github.com)**  

  High-performance open-source bidirectional webhooks gateway written in Go handling both incoming webhook ingestion (from Stripe, Shopify, GitHub) and outgoing customer webhook delivery at scale.



- **[Outpost (`hookdeck/outpost`)](https://github.com)**  

  Modern open-source outbound event and webhook delivery infrastructure built by Hookdeck supporting multi-destination fan-out (Webhooks, AWS SQS, RabbitMQ, GCP Pub/Sub), retries, and customer portals.



- **[Hook0 (`hook0/hook0`)](https://github.com)**  

  Open-source, self-hostable Webhooks-as-a-Service (WaaS) platform written in Rust providing multi-tenant subscription management, HMAC signing, automatic retries, and a React management UI.



- **[Standard Webhooks (`standard-webhooks/standard-webhooks`)](https://github.com)**  

  Community-driven open-source specification and multi-language SDKs (TypeScript, Python, Go, Rust, Java, Ruby, PHP, C#) standardizing webhook payload envelopes, timestamps, and HMAC signatures.



- **[Webhook (`adnanh/webhook`)](https://github.com)**  

  Lightweight, zero-dependency open-source incoming webhook server written in Go that creates HTTP endpoints to verify HMAC signatures/headers and trigger shell scripts or automation hooks.



- **[Webhook.site Open-Source (`webhooksite/webhook.site`)](https://github.com)**  

  Self-hosted open-source edition of Webhook.site built with Laravel and Angular for inspecting, debugging, and scripting responses to incoming HTTP webhooks privately.



- **[Inngest (`inngest/inngest`)](https://github.com)**  

  Open-source event-driven durable execution engine and local dev server empowering developers to write fault-tolerant, step-by-step event consumers, cron jobs, and fan-out workflows over HTTP.



- **[Trigger.dev (`triggerdotdev/trigger.dev`)](https://github.com)**  

  Modern open-source background jobs and event-driven workflow framework for TypeScript featuring zero-timeout durable tasks, concurrency queues, real-time streaming runs, and webhook triggers.



- **[n8n (`n8n-io/n8n`) & Activepieces (`activepieces/activepieces`)](https://github.com)**  

  Self-hostable visual workflow automation platforms offering instant webhook triggers, payload transformations, conditional routing, and 400+ pre-built SaaS API integrations.



- **[Kestra (`kestra-io/kestra`)](https://github.com)**  

  Declarative, event-driven open-source orchestration platform using YAML workflows to react to incoming webhooks, Kafka/NATS messages, and file arrivals with full execution observability.



- **[CloudEvents (`cloudevents/spec` & SDKs)](https://github.com)**  

  CNCF graduated open specification and multi-language SDK ecosystem standardizing event metadata envelopes across HTTP webhooks, Kafka, NATS, MQTT, and serverless runtimes.



- **[AsyncAPI (`asyncapi/spec` & `asyncapi/cli`)](https://github.com)**  

  Linux Foundation open-source specification (the "OpenAPI for Event-Driven Architectures") for documenting, validating, and generating code for webhooks, Kafka topics, WebSockets, and AMQP brokers.



- **[Knative Eventing (`knative/eventing`)](https://github.com)**  

  CNCF open-source Kubernetes-native event routing framework connecting CloudEvents sources, Brokers, Triggers, and dead-letter sinks to autoscaling HTTP services.



- **[NATS (`nats-io/nats-server`) & Apache Kafka (`apache/kafka`)](https://github.com)**  

  Foundational open-source distributed messaging and event streaming backbones powering high-throughput internal event buses behind external webhook gateways.



- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  

  Ultra-fast, single-binary open-source stream processor written in Go bridging incoming HTTP webhooks to Kafka, NATS, SQS, PostgreSQL, and S3 with stateless Bloblang mappings.



- **[Pangolin (`fosrl/pangolin`) & Cloudflare `cloudflared` (`cloudflare/cloudflared`)](https://github.com)**  

  Self-hosted tunneled reverse-proxy managers and outbound-only tunnel daemons exposing local development or private webhook receivers securely over HTTPS without opening firewall ports.



- **[bore (`ekzhang/bore`) & frp (`fatedier/frp`)](https://github.com)**  

  Minimalist, ultra-fast open-source TCP/HTTP tunneling tools written in Rust and Go (self-hosted ngrok alternatives) for forwarding public webhook traffic to localhost during development.



- **[localtunnel (`localtunnel/server` & `localtunnel/localtunnel`)](https://github.com)**  

  Simple, popular open-source Node.js tunneling client and server giving local web servers a public HTTPS URL in one command for instant Stripe/GitHub webhook testing.



- **[Valkey (`valkey-io/valkey`) & BullMQ (`taskforcesh/bullmq`)](https://github.com)**  

  Battle-tested open-source in-memory datastore and Node.js distributed queue engine implementing exponential backoff retries, rate-limited delivery workers, and dead-letter queues for custom webhook systems.



### Additional Strong Open-Source Options
