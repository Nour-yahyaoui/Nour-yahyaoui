<h1 align="center">Nour Yahyaoui - 19 </h1>

<p align="center"> Full-stack developer from Tunisia · crates.io · npm · PyPI package developer <br/> 3 years of freelance and client work · Open to freelance and collaboration. <br/> Tunisia (UTC+1) · Arabic / French / English · remote-friendly </p>

<p align="center"> <a href="https://nour-yahyaoui.vercel.app">Portfolio</a> · <a href="https://www.linkedin.com/in/nour-yahyaoui-86987b36b">LinkedIn</a> · <a href="https://codeberg.org/nour-yahyaoui">codeberg </a> </p>

About
I build web, desktop and tooling projects end to end: frontend, backend, database and deployment. I started with Python and the web, moved through React, Next.js and serverless, and now go deeper into Rust for fast, secure backends and native software.

Right now: writing production-grade Actix Web servers (REST routes, auth, rate limiting, caching) and shipping side projects in public.

Main project
Monco — live at monco.vercel.app, and the project I build most. Production-grade, and still hardening it: github.com/Nour-yahyaoui/monco.

Monco is an AI tutor for Tunisian students preparing for the Baccalauréat (4ème Sciences de l'Informatique), built around one idea: the tool is not only supposed to return an answer, but to help a student follow the method, check their work and understand why a solution works. It brings Chat, Study and Max into a single workspace — conversational follow-ups, exam-focused, subject-aware explanations, and deeper reasoning with a larger context budget — with streamed SSE responses, saved conversations, feedback, usage visibility and image attachments.

It is curriculum-aware, not generic: a set of subject guides (Algorithmique & Programmation, Mathématiques, Sciences Physiques, STI) in rules/ is selected per question, alongside PostgreSQL full-text retrieval over curated chunks — not vector embeddings. The architecture is Next.js App Router + React + TypeScript on Vercel, Neon PostgreSQL for accounts, sessions, messages, daily usage, rule overrides and the knowledge base, Neon S3-compatible object storage for exam images, Google OAuth, Groq/Arena-compatible providers for text and vision, and admin tools for usage/request diagnostics and controlled rule management. A stdlib-only Python CLI (main.py) shares the same subject rule files.

Because it's a live product, the engineering is taken seriously: an audit (AUDIT.md) drove hardening work — token reserve/settle with idempotency, per-route rate limiting, /api/ready, deploy-time migrations, HSTS, Origin checks on mutating requests and browser integration of telemetry — plus a unit and DB test suite (1,200+ tests), an evals baseline and a golden prompt set. monco.vercel.app is the application and the-monco.vercel.app is the product landing page. Honest limitations: OCR-first image review is not implemented yet, knowledge retrieval is lexical full-text search, and model explanations can be wrong — always verify against the exercise and official materials.

Featured projects
+40 portfolio projects — these three are just the summary, and there's much more:

Project	What it does	Stack
Monco	Main project — production-grade AI tutor for Tunisian Baccalauréat students: Chat/Study/Max modes, curriculum-aware guidance, SSE streaming, saved conversations, image questions. Live at monco.vercel.app	Next.js, React, TypeScript, Neon PostgreSQL, Groq/Arena, Python
RustPad	Native desktop Word (.docx) and vector PDF studio. Single 4.96 MB executable, zero crates.io dependencies.	Rust, Win32/X11
AgencyOS	Multi-tenant platform for agencies: clients, Kanban delivery, scoped client portal, support, documents, Stripe billing.	Next.js, NestJS, PostgreSQL, Prisma
Also in the wild: nour-code, Matjari, anarIDE, rusturbo, actix-icons, pipsy, bidi-kit …

Published packages
env-sentry downloads rusturbo downloads bidi-kit downloads

Package	Install	What it does
actix-icons	cargo add actix-icons · npm i actix-icons	2,144 consistent SVG icons compiled into your program: zero-dependency, no_std Rust crate plus a JS/TS package, with CDN-ready SVGs and a searchable gallery.
pipsy	cargo add pipsy · npm i @nour-yahyaouii/pipsy · pip install pipsy-py	42 big, friendly animated SVG illustrations for web apps — characters, app states and math visualizations — compiled into your program: zero-dependency, no_std Rust crate plus JS/TS and Python packages (Flask/Django ready), with a searchable gallery.
env-sentry	pip install env-sentry	Zero-dependency CLI that catches .env drift, leaked secrets and missing .gitignore entries.
rusturbo	npm i -g rusturbo	Rust compilation accelerator: reuses build artifacts, drives mold/lld + sccache, benchmarks real builds.
bidi-kit	npm i bidi-kit	Zero-dependency toolkit for mixing Arabic/RTL and Latin/LTR text cleanly in TypeScript/JS.
Tech stack
Languages: Rust · TypeScript · JavaScript · Python

Frontend: React · Next.js · Tailwind CSS · React Native (Expo) · dioxus

Backend: Actix Web · NestJS · Node.js · FastAPI · REST · WebSocket

Data: PostgreSQL · Prisma · Neon · Redis

Tools: Git · Vercel · Render · Ollama · docker

Stats
<p align="center"> <img height="170" src="https://github.com/Nour-yahyaoui/Nour-yahyaoui/raw/main/.github/assets/top-langs.svg" alt="Most used languages" /> </p>

<p align="center"> Let's build something. <a href="https://nour-yahyaoui.vercel.app">Get in touch →</a> </p>
