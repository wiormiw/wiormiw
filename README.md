<div align="center">

<img src="assets/trainer-card.svg" alt="Wijoyo Raharjo (Joy), after-hours backend tinkerer: C#/.NET, TypeScript, Python. Stats: Tsundoku 750+ tests; Akashic Records 670+ tests; a goal-year folded in 5 ms; now catching applied AI, about a third of the way." width="840" />

<a href="https://wiormiw-porto.wwijoyo2.workers.dev/"><img src="assets/badge-portfolio.svg" alt="Portfolio" /></a>
<a href="mailto:wwijoyo2@gmail.com"><img src="assets/badge-email.svg" alt="Email" /></a>

</div>

## A wild Joy appeared!

This is where I play after hours. I build backends for fun, then take them apart to see what the
runtime does underneath: the event loop, worker threads, memory, what happens when a socket dies
without saying goodbye. Most of what's here is me asking "how would I make this not fall over?" and
then over-engineering the answer on purpose.

I wanted to make games first: a Construct 2 game and a Scratch one, long before Godot. Web won me
over because it can do almost anything. I started with plain HTML, CSS and JavaScript, never warmed
to frontend frameworks, and moved to the backend: Django, Fastify and Fiber on my own, then FastAPI,
Fastify and Express at work, with the odd Rust relay and Go script along the way. Now I'm making
games again, after hours, in C#.

<details open>
<summary><b>🎒 Current quest: applied AI</b></summary>

For the next few months I'm learning to put AI into real products without trusting it blindly:
structured output that gets checked by plain rules, evals before prompts, fallbacks when a provider
is down, and local models when the data shouldn't leave the machine. Tsundoku's planner is the
training ground.

</details>

<details open>
<summary><b>📌 Party (top projects)</b></summary>

- **[Pokémon In Home](https://github.com/wiormiw/PokemonInHome)**: catch, trade and battle with the friends you actually know, live. ASP.NET Core on .NET 11 with Clean Architecture and an outbox, SignalR for the live parts, and a .NET MAUI Android app on the same API. Original music, written as notes. A fan project to learn from; 260+ tests.
- **[Tip Of Iceberg](https://github.com/wiormiw/tip-of-iceberg-releases)**: a small, dark 3D adventure in Godot and C#, with four endings. **[Check my game! ▶ Free download](https://github.com/wiormiw/tip-of-iceberg-releases/releases/latest)** for Windows, macOS and Linux.
- **[Tsundoku](https://github.com/wiormiw/tsundoku)**: a goal tracker that fights my own procrastination. A Bun API calls a .NET engine in-process, on worker threads; an outbox for jobs, realtime sync, load shedding, and an AI planner that turns a video into a plan, which the engine checks like any hand-written one. Speech to text runs locally. 750+ tests.
- **[Akashic Records](https://github.com/wiormiw/akashic-records)**: each post is checked against its community's topic by embeddings from a hosted or self-hosted model, and a model outage never blocks posting. 670+ tests.
- **[LazyCVE](https://github.com/wiormiw/lazy-cve)**: local-first vulnerability intel. AI agents ask it about CVEs over MCP, search is local and semantic, and a calibrated model guesses what gets exploited next (and admits when it doesn't know).
- **[Old Country](https://github.com/wiormiw/old-country)**: self-hosted music, offline library plus YouTube Music, one API for desktop and Android.

</details>

<details>
<summary><b>🧰 Stack, as a Pokédex</b></summary>

<div align="center">
<img src="assets/pokedex.svg" alt="Stack Pokédex: 35 caught, 7 seen. Full list below." width="840" />
</div>

- **Caught** (used and comfortable with it): C#/.NET (ASP.NET Core, EF Core, SignalR, .NET MAUI, Aspire, Godot), TypeScript, PostgreSQL, Python (FastAPI, Django, SQLAlchemy, Alembic), Go (Fiber, chi, sqlc + pgx, GORM), Java (Swing, Spring Boot), Hono, Drizzle, Node.js, Bun, Redis/Valkey, Docker, Linux (RHEL), RabbitMQ, NestJS, Better Auth, Prisma, TypeORM, React, Next.js, Auth.js (NextAuth), shadcn/ui, Zustand, TanStack Query, Tiptap, Vue, Nuxt, Pinia, Turborepo.
- **Seen** (tried, learning or explored): Kotlin, Rust (learning), Kafka, Elasticsearch, pgvector, MCP, OpenTelemetry.

</details>

<details>
<summary><b>👋 Say hello</b></summary>

[Portfolio](https://wiormiw-porto.wwijoyo2.workers.dev/) · [Email](mailto:wwijoyo2@gmail.com)

</details>
