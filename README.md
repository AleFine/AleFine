<div align="center">

<img src="./assets/banner.svg" alt="Kevin Parimango - Backend &amp; Applied AI Engineer" width="100%" />

<a href="https://github.com/AleFine">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=6366F1&center=true&vCenter=true&width=640&lines=Backend+%26+Applied+AI+Engineer;Real-time+voice+agents+%F0%9F%8E%99%EF%B8%8F;Financial+systems+that+never+lose+a+cent+%F0%9F%92%B8;Deterministic+%C2%B7+Low+latency+%C2%B7+Observable" alt="Typing SVG" />
</a>

<br/>

![Location](https://img.shields.io/badge/Trujillo%2C%20Peru-Remote-0f172a?style=for-the-badge&logo=googlemaps&logoColor=white)
![Spanish](https://img.shields.io/badge/Spanish-Native-6366f1?style=for-the-badge)
![English](https://img.shields.io/badge/English-B1%20(technical%20reading)-6366f1?style=for-the-badge)

</div>

---

## 👋 About me

I'm a software engineer focused on **backend systems** (Node.js / NestJS, Python) and **production conversational AI**.

I like building things that have to be *right*: strictly consistent financial architectures, multi-tenant speech-to-speech voice platforms and RAG pipelines, with an eye on **determinism, low latency, observability and operating cost**.

- 🎙️ Currently working on **real-time voice agents** and the infrastructure around them
- 💳 Experience designing **ledger-based financial systems** with event sourcing and idempotency
- 🧪 I care about **evaluation**: if an LLM is in production, it should be measured
- 🎓 Systems Engineering, Universidad Nacional de Trujillo

## 🛠️ Tech stack

**Core backend & frontend**

<img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,py,postgres,redis,react,nextjs&theme=dark" alt="Core stack" />

**Applied AI & voice**

![Speech-to-Speech](https://img.shields.io/badge/Speech--to--Speech-6366f1?style=flat-square)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio%20Media%20Streams-F22F46?style=flat-square&logo=twilio&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit%20%2F%20SIP-1a1a1a?style=flat-square)
![Pipecat](https://img.shields.io/badge/Pipecat-0f172a?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Qdrant%20%2B%20BGE--M3-DC244C?style=flat-square)
![Function Calling](https://img.shields.io/badge/Function%20Calling-6366f1?style=flat-square)
![LLMOps](https://img.shields.io/badge/LLMOps-LLM--as--judge%20%C2%B7%20Guardrails%20%C2%B7%20Cost%20control-0f172a?style=flat-square)

**Architecture & data**

![DDD](https://img.shields.io/badge/DDD-0f172a?style=flat-square)
![Event Sourcing](https://img.shields.io/badge/Event%20Sourcing-0f172a?style=flat-square)
![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-0f172a?style=flat-square)
![Transactional Outbox](https://img.shields.io/badge/Transactional%20Outbox-0f172a?style=flat-square)
![RLS](https://img.shields.io/badge/Row--Level%20Security-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![REST](https://img.shields.io/badge/REST-009688?style=flat-square)
![SSE](https://img.shields.io/badge/SSE-0f172a?style=flat-square)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=grpc&logoColor=white)

**Infrastructure & quality**

<img src="https://skillicons.dev/icons?i=docker,aws,githubactions,git&theme=dark" alt="Infra" />

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%C2%B7%20S3%20%C2%B7%20CloudFront%20%C2%B7%20Lambda-232F3E?style=flat-square)

<details>
<summary><b>Also worked with</b></summary>
<br/>

<img src="https://skillicons.dev/icons?i=java,spring,mysql,laravel&theme=dark" alt="Also worked with" />

</details>

## 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ Multi-tenant AI voice agents</h3>
      <p>SaaS platform for clinics. Voice engine migrated from an STT–LLM–TTS cascade to WebSocket speech-to-speech over Twilio Media Streams and LiveKit/SIP.</p>
      <ul>
        <li>Time to first audio: <b>~2 s → &lt;500 ms (p95)</b> at 120 concurrent calls</li>
        <li>Python state-machine orchestrator: <b>-50% tokens per call</b></li>
        <li><b>88%</b> booking success, <b>-42%</b> cost per call</li>
      </ul>
      <sub><code>Python</code> · <code>WebSocket</code> · <code>Twilio</code> · <code>LiveKit</code> · <code>LLM-as-judge</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3>💳 Payments &amp; wallets ledger</h3>
      <p>Trading platform module built with DDD and an immutable, event-sourced ledger with idempotent operations.</p>
      <ul>
        <li><b>60,000</b> monthly transactions, zero balance discrepancies</li>
        <li>Stripe + USDT (TRC20 / BSC) deposits via Redis Pub/Sub and SSE</li>
        <li>Credit time: <b>25 min → seconds</b></li>
      </ul>
      <sub><code>NestJS</code> · <code>PostgreSQL</code> · <code>Event Sourcing</code> · <code>Redis</code> · <code>Next.js</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔎 Multi-tenant RAG at scale</h3>
      <p>Semantic search with BGE-M3 and Qdrant over gRPC (int8 quantization, 90k documents), synced from PostgreSQL through a transactional outbox with backpressure.</p>
      <sub><code>Qdrant</code> · <code>BGE-M3</code> · <code>gRPC</code> · <code>Outbox</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3>📊 Secure AI-powered BI</h3>
      <p>Voice assistant that generates ECharts dashboards on top of a semantic layer with an allowlist and a parameterized SQL compiler (zero LLM interpolation), RLS, CASL permissions, kill switches and fail-closed auditing.</p>
      <sub><code>ECharts</code> · <code>RLS</code> · <code>CASL</code> · <code>SQL</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📡 Wialon – SUTRAN telemetry gateway</h3>
      <p>Ingestion service (REST, WebSocket, polling) with asynchronous processing to validate and transmit regulatory reports for 160 vehicles in real time.</p>
      <sub><code>Bull</code> · <code>Redis</code> · <code>PostgreSQL</code> · <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <h3>🏢 ERP with Clean Architecture</h3>
      <p>Master Data and Logistics modules digitizing 1,200 daily operations, with CI/CD to AWS that cut release time from hours to under 8 minutes.</p>
      <sub><code>NestJS</code> · <code>Next.js</code> · <code>GraphQL</code> · <code>GitHub Actions</code> · <code>AWS</code></sub>
    </td>
  </tr>
</table>

## 📈 GitHub stats

<div align="center">

<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=AleFine&theme=tokyonight" alt="GitHub stats" />
<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=AleFine&theme=tokyonight" alt="Most used languages" />

<img src="https://streak-stats.demolab.com?user=AleFine&theme=tokyonight&hide_border=true" alt="GitHub streak" />

<img src="https://ghchart.rshah.org/6366f1/AleFine" alt="Contribution graph" width="90%" />

</div>

## 🤝 Let's connect

<div align="center">

<a href="mailto:keving.kpg@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/kevin-e-parimango-gómez-832315174"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://wa.me/51929686486"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=AleFine&color=6366f1&style=flat-square" alt="Profile views" />

<sub>*Deterministic systems, low latency, and costs under control.*</sub>

</div>
