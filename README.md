![Gustavo Aragão — Senior Backend Engineer. A load balancer routes requests to two servers that share a database.](./backend.svg)

<p align="center">
  <a href="https://www.linkedin.com/in/gustavo-aragao/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://drawntoscale.dev/"><strong>Play Drawn to Scale</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/duroteus/notes">Notas em PT-BR</a>
</p>

Before software, I studied law and worked in restaurant kitchens. I still spend a lot of time thinking about queues.

### Systems I've shipped

**~4 million notifications a day.** Our queue was growing, and PostgreSQL was the bottleneck. As lead backend engineer, I deduplicated jobs with BullMQ and Redis, batched writes and tuned worker concurrency to fit the connection pool.

**14 ERP modules in five months.** I built a construction ERP with help from Claude Code. **80+ people use it daily.** Automated checks enforce module boundaries, PostgreSQL controls row-level access, and CI runs **400+ security tests**.

### [Drawn to Scale](https://github.com/duroteus/drawn-to-scale)

A server starts returning errors so fast that the load balancer keeps sending it traffic. **Can you keep checkout running?**

That's one of the challenges in my system design game. Connect the parts, run a load test and rewind to see where requests failed.

**[Play in English →](https://www.drawntoscale.dev/?lang=en)** · [Jogar em português](https://www.drawntoscale.dev/?lang=pt) · [Read the simulation engine](https://github.com/duroteus/drawn-to-scale/blob/main/src/engine/simulate.ts)

### Inside the code

| Start here | What to look for |
| --- | --- |
| [RabbitMQ worker](https://github.com/duroteus/crypto-alert/blob/main/apps/worker/src/btc-volatility-worker.ts) | Two retry delays and a dead-letter queue for failed jobs. |
| [NestJS session tests](https://github.com/duroteus/auth-nest/blob/main/test/integration/sessions.e2e.spec.ts) | How login sets a session cookie and logout clears it. |
| [RAG pipeline](https://github.com/duroteus/semantic-search-api/blob/main/src/rag/ragService.js) | How pgvector results are put back in document order. |
| [Strategy pattern](https://github.com/duroteus/design-patterns/tree/main/src/patterns/strategy) | How to add discount rules without rewriting checkout. |

<details>
<summary>My tech stack</summary>

**Backend** · Node.js, TypeScript, NestJS, Fastify, Docker<br>
**Data and messaging** · PostgreSQL, Redis, BullMQ, RabbitMQ<br>
**Mobile** · Expo and Supabase for a project under NDA

</details>

[Por que uma única requisição pode travar uma API Node.js?](https://github.com/duroteus/notes/blob/main/nodejs/NodeJsRuntimeFailureGuide.md) · PT-BR
