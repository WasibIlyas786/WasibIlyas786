<h1 align="center">Wasib Ilyas</h1>
<p align="center"><b>Senior Frontend Developer · Full-stack product engineer</b><br/>Twaddan LLC · Founder, Subpanel · Building Dawnly<br/>United Arab Emirates · open to remote roles</p>

<p align="center">
<a href="https://v3-portfolio-website.vercel.app"><img src="https://img.shields.io/badge/Portfolio-v3--portfolio-0f172a?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/wasibilyas/"><img src="https://img.shields.io/badge/LinkedIn-wasibilyas-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:contact@wasibilyas.com"><img src="https://img.shields.io/badge/Email-contact@wasibilyas.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

I design, build and run web products end to end: typed React and Next.js frontends, the APIs and data models behind them, and the cloud they run on. I like server-first rendering, strict TypeScript, row-level security in the database, and shipping small, measurable improvements.

## Products I build

| | Product | Stack | Status |
|---|---|---|---|
| 🌅 | **[Dawnly](https://dawnly.dev)**: daily job brief for UAE and remote roles, with a reviewed-by-you application workflow | Expo SDK 58 · React Native · Expo Router · Next.js 16 · Supabase (Postgres, RLS, Storage) · Claude API | In development |
| 💳 | **[Subpanel](https://subpanel.io)**: subscription, card and invoice tracking for teams | Next.js 16 (App Router, React 19) · TypeScript · Tailwind v4 · Supabase Auth + Postgres · Paddle · Resend · Vercel | Live |
| 🧑‍💻 | **[Personal website](https://v3-portfolio-website.vercel.app)** | Next.js · React Three Fiber · Framer Motion | Live |

### Subpanel architecture

```mermaid
flowchart LR
  U[Browser] --> P[proxy.ts<br/>session refresh + redirects]
  P --> RSC[Next.js 16 App Router<br/>Server Components + Server Actions]
  RSC --> DAL[Data Access Layer<br/>requireSession]
  DAL --> DB[(Supabase Postgres<br/>RLS on every table)]
  PD[Paddle webhooks] --> API[Route handlers]
  CR[Vercel cron] --> API
  API --> DB
  API --> EM[Resend email]
```

- **Auth enforced twice:** the proxy does optimistic redirects, and a Data Access Layer in the dashboard layout is the authoritative check.
- **Security in the database:** about 13 tables with row-level security (34 policies), helper functions and a trigger that creates the profile row on sign-up. I debugged and fixed a recursive-policy problem early on.
- **Billing:** Paddle checkout and webhook-driven subscription state, with a separate sandbox environment on its own Supabase project.
- **Server-first:** data is read in Server Components, so there is one round trip and little client JavaScript.

### Dawnly architecture

```mermaid
flowchart LR
  A[iPhone app<br/>Expo + React Native] --> S[(Supabase<br/>Postgres + RLS + Storage)]
  W[Next.js site<br/>MDX blog, waitlist API] --> S
  F[Public ATS and remote job feeds] --> S
  S --> B[Daily brief]
  S --> R[AI resume tailoring<br/>reviewed and edited by the user]
```

- **Principles:** never auto-apply, every AI edit is reviewed by the user, and job data comes only from public ATS feeds, remote feeds and licensed sources (no scraping of job boards that forbid it).
- **Data:** three SQL migrations cover the core schema, AI and resume storage, and feedback, with RLS on every table.

## Day job: Twaddan

I work on a UAE services platform, mostly on the web apps that operations, support and logistics teams use all day.

- Next.js 16, React 19 and TypeScript dashboards with TanStack Query and Table, Radix UI, Zod validation and NextAuth role-based access.
- Real-time features over Socket.IO, Kafka and Redis, with gRPC and GraphQL services behind them.
- Messaging and call-centre integrations (WhatsApp Cloud API, 3CX) and document OCR.
- Cost work on AWS: moved ETA routing from a paid maps API to a self-hosted OSRM service on EKS, with a Redis-controlled gradual rollout and automatic provider fallback.
- Delivery on Docker and Kubernetes, with Sentry, PostHog and OpenObserve for monitoring.

## Tech

![Skills](https://skillicons.dev/icons?i=ts,js,react,nextjs,tailwind,nodejs,express,graphql,postgres,prisma,redis,kafka,docker,kubernetes,aws,python,git,figma&perline=9)

| Area | What I use |
|---|---|
| **Frontend** | React 19, Next.js 16 (App Router, Server Components, Server Actions), TypeScript, Tailwind v4, Radix UI, TanStack Query and Table, Zod, Framer Motion, React Three Fiber |
| **Mobile** | Expo, React Native, Expo Router |
| **Backend** | Node.js, Express, Prisma, GraphQL, gRPC, Socket.IO, Kafka, Redis |
| **Data** | PostgreSQL, Supabase (Auth, RLS, Storage, migrations), MongoDB |
| **Cloud and ops** | AWS (S3, EKS, Amplify, Location Service), Docker, Vercel, Sentry, PostHog |
| **Payments and email** | Paddle, Resend |
| **AI** | Claude API for drafting features with a human review step |

## How I work

- **Type-safe end to end:** strict TypeScript and schema validation at the edges.
- **Secure by default:** least-privilege access in the database, not just in the UI.
- **Measure, then optimise:** cost and latency changes ship behind flags, with a fallback.
- **Ship small:** vertical slices that reach users, not long-lived branches.

Most of my recent code is in private repositories, so ask and I'll walk you through it.
