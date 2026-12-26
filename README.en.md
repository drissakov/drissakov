<p align="center">
  <img src="assets/header.svg" alt="Damir Issakov — Software Engineering · Mobile · Backend · Web" width="100%" />
</p>

<p align="center">
  <a href="README.md">Русский</a> · English · <a href="https://github.com/drissakov?tab=repositories">All repositories</a>
</p>

<table>
<tr>
<td width="140">
  <img src="assets/damir.png" alt="Damir Issakov at his laptop" width="120" />
</td>
<td>

## Hi, I'm Damir

Software Engineering student at **Astana IT University**.

I build Android apps, backend APIs, and web interfaces. My projects span personal finance, urban planning, online booking, live-event tooling, and educational games.

`Kotlin` · `Go` · `Java` · `Python` · `TypeScript`

🟢 **Open to internships** — Android / Backend / Full-stack. Reach me: Telegram **[@dgsq1](https://t.me/dgsq1)** · [LinkedIn](https://www.linkedin.com/in/damir-issakov-00573436b/) · [email](mailto:isakovdamirforwca@gmail.com)

</td>
</tr>
</table>

## Main projects

### [MoneyFlow](https://github.com/drissakov/moneyflow)

**Personal finance · Android + custom API · MVP**

An app for tracking income and expenses: multiple accounts, categories and subcategories, monthly analytics with charts. Supports 11 currencies, net balance estimation, and conversion via Frankfurter exchange rates.

- Android client with a local Room cache and session storage via the Android Keystore.
- Go API backed by PostgreSQL, with registration, login, and idempotency protection against duplicate writes.
- OpenAPI spec, migrations, Docker Compose, and GitHub Actions checks.

**Stack:** `Kotlin` `Jetpack Compose` `Material 3` `Coroutines / StateFlow` `Room` `Retrofit / OkHttp` · `Go` `Gin` `GORM` `PostgreSQL` · `Docker` `Caddy` `GitHub Actions`

### [CubeDiploma Studio](https://github.com/drissakov/cube-diploma-studio)

**Tool used at real competitions · Web + Windows · In production**

A web app and a Windows build that generate participant and volunteer certificates, podium awards, and name badges for speedcubing (World Cube Association) competitions. Actively used at real tournaments, not just a classroom exercise.

- Bulk PDF generation from CSV participant lists, with manual editing and name-blank templates for on-site printing.
- Automatic badge layout on A4 sheets accounting for margins, gaps, and 90° rotation.
- Auto-deploy of the web version via Cloudflare Workers Builds on every push to `main` (`npm test && npm run build` → `wrangler deploy`); a separate Windows build via PyInstaller.

**Stack:** `JavaScript` `Vite` `Cloudflare Workers` · `Python` `PyInstaller` · custom-built PDF and layout engine

[Open the studio ↗](https://cube-diploma-studio.queueless.workers.dev/)

### [QueueLess](https://github.com/drissakov/QueueLess)

**Online booking for small businesses · In progress**

The foundation of a service-booking SaaS. Currently built: a responsive landing page, an availability-check endpoint, and Cloudflare Workers deployment config. Database clients and a Better Auth scaffold are in place; authentication and booking flows are the next milestones.

**Frontend:** `Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4` `shadcn/ui` `Radix`
**Backend foundation & infra:** `Neon PostgreSQL` `Drizzle ORM` `Better Auth` `Zod` `OpenNext` `Cloudflare Workers`

[Open the landing page ↗](https://queueless.queueless.workers.dev)

## Hackathons

### [Qadam Astana · QBERS](https://github.com/drissakov/hackatonqbersGDG)

**Things to do in Astana · Team hackathon MVP**

A service that helps pick where to go in Astana based on time available, starting point, and budget. Suggests up to three distinct options with reasoning, source links, and an estimated visit duration.

- UI in **Kazakh, Russian, and English**, a map, manual coordinate entry, and geolocation with user consent.
- Repeatable import of **985 real places from OpenStreetMap** across seven categories; lexical and vector search over the corpus with provenance tracking.
- A separate event search; unknown prices, hours, and travel time are explicitly flagged.

**My contribution:** React/TypeScript frontend, kk/ru/en localization, API and UI-state integration, OpenStreetMap data import and quality checks, the event-search module, session checks, and UI/API contract tests.

**Project stack:** `React` `TypeScript` `Vite` `i18next` · `Python` `FastAPI` `Pydantic` · `Supabase PostgreSQL` `PostGIS` `pgvector` · `OpenAI Responses` `OpenStreetMap` · `Docker` `GitHub Actions` `Render`

[Open the demo ↗](https://qadam-astana.onrender.com/)

### [Astana Budget Planner · QBERS](https://github.com/BAITC-Hacks/hack-b53220ee-qbers)

**HackAlem · Astana Innovations Track · Team hackathon prototype**

As part of team **QBERS**, built a tool for modeling Astana's city budget. The app allocates funds across five areas: transport, greenery, social services, safety, and municipal services.

- Interactive **2GIS** map with districts and infrastructure, scenarios for adding bus stops and planting trees, before/after comparisons.
- Budgets and scenarios saved to **PostgreSQL**, with server-side validation and currency conversion.
- An AI assistant for budget allocation via the **OpenAI API**, PDF report generation, and UI translation via Google Cloud Translation.

**My contribution:** the team/contacts page, overall navigation, mail-service links, and participant portrait display.

**Project stack:** `JavaScript` `React 19` `Vite 8` `CSS` `dnd-kit` · `Python` `Django` `PostgreSQL` · `2GIS MapGL` `OpenAI API` `Google Cloud Translation` `fpdf2` `Docker Compose`

<sub>Scenario modeling built for the hackathon; the repository is archived.</sub>

## Web and coursework projects

### [EsportsHub](https://github.com/drissakov/EsportsHub)

**Esports website · Team coursework project**

A responsive six-page frontend prototype: events, teams, players, mock leaderboards, and community. Mobile menu and carousel built with CSS only. My contribution — the home page and events section.

**Stack:** `HTML5` `CSS3` `Bootstrap 5.3` `Flexbox` `CSS Grid` · Static site, no backend.

### [Defense Lab](https://github.com/drissakov/web-midterm-preparation)

**Web development study guide and practice lab**

A Russian-language companion for a web-dev project defense: 32 topics, 12 self-check questions, and 36 defense answers. Interactive Flexbox and Grid examples, a walkthrough of EsportsHub, a glossary, and a print-ready version. Works offline; all interactivity is CSS-only.

**Stack:** `HTML5` `CSS3` `Flexbox` `CSS Grid` `:has()` `details / summary` · No JavaScript, no external dependencies.

### [Marine Battle](https://github.com/drissakov/FinalProject)

**Battleship · Python desktop · Team coursework project**

A GUI game: play against a computer opponent with randomized moves, or two players on one machine. Manual ship placement and rotation, hit/win detection, move history saved to JSON and CSV.

My contribution — the computer opponent, file handling, unit tests, regular expressions, decorators and generators, and GUI integration.

**Stack:** `Python` `Tkinter` `unittest` `JSON` `CSV`

### [University OOP](https://github.com/drissakov/unioop)

**Student records system · OOP coursework project**

Models for students, instructors, and groups; search, filtering, and sorting. The console app supports full CRUD via JDBC and PostgreSQL. The web layer adds a GET/POST API and a basic UI; the add-form integration is still in progress.

**Stack:** `Java 17` `Spring Boot 3.3` `Maven` `PostgreSQL` `JDBC` `HTML` `CSS` `JavaScript`

## Technologies across my projects

| Area | Technologies |
|---|---|
| **Android** | Kotlin, Jetpack Compose, Material 3, Coroutines, Room, Retrofit |
| **Backend** | Go, Gin, GORM; Java, Spring Boot, JDBC; Python, Django, FastAPI, Pydantic |
| **Web** | JavaScript, TypeScript, Next.js, React, Vite, Tailwind CSS, HTML, CSS, Bootstrap |
| **Data & APIs** | PostgreSQL, Supabase, PostGIS, pgvector, Neon, Drizzle ORM, REST, OpenAPI, JSON, CSV |
| **Maps & AI** | OpenStreetMap, 2GIS MapGL, OpenAI API / Responses, Google Cloud Translation |
| **Desktop & testing** | Python, Tkinter, unittest, pytest, Vitest, Testing Library |
| **Tooling & deployment** | Git, Gradle, Maven, Docker, Docker Compose, Caddy, GitHub Actions, Cloudflare Workers, Render, PyInstaller |

<sub>Damir Issakov · <a href="https://github.com/drissakov">@drissakov</a> · Astana IT University</sub>
