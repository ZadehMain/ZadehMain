# Khalid Isazade

**Full-stack developer · AI integration · bots and automation**

I build web products used by real people, end to end: database and backend, user interface, AI features and server operations. My biggest project is **TezBaza**, a platform that gathers rental and sale listings across Baku into a single dashboard.

- GitHub: [github.com/ZadehMain](https://github.com/ZadehMain)
- Languages: Azerbaijani, Turkish, English, Russian

---

## Projects

### TezBaza — real estate listings platform ([tezbaza.az](https://tezbaza.az))
Automatically collects listings from 11 Baku listing sites, merges duplicates and shows them to real estate agents in one dashboard. The database holds over 249,000 listings, with around 6,000 new ones added daily. The source code is closed; the product is live.

Key features:
- **Live dashboard** — filters, metro map, map view (schematic, satellite, 3D), draw an area to search inside it
- **AI chat** — ask by text or voice; the assistant searches listings, applies filters and shows clients (Gemini with function calling)
- **AI client matching** — notifies the agent when a new listing fits a client's request
- **Search by photo** — upload a picture and find the same property on every site (perceptual hashing + Google Lens)
- **Watermark removal** — other sites' logos are removed from listing photos with AI (LaMa model)
- **Browser extensions** — post a listing to several sites in one click, WhatsApp integration
- **Plans, payments, agency accounts**, multilingual interface (AZ / RU / EN)

Tech stack:
| Area | Used |
|---|---|
| Frontend | HTML, CSS, JavaScript, Leaflet and MapLibre (maps), PWA |
| Backend | Self-hosted Supabase: PostgreSQL 17, Auth, Realtime, Edge Functions (Deno / TypeScript), pg_cron |
| AI | Google Gemini API (chat, function calling, speech-to-text, matching), Replicate (LaMa), OpenCV |
| Data collection | Python, Playwright, requests, proxy rotation, scrapers for 11 sites |
| Images | Cloudflare R2, perceptual hashing, Pillow, NumPy |
| Infrastructure | Linux VPS, Docker, nginx, systemd, Cloudflare (CDN, DNS), Resend (email) |
| Browser extensions | Chrome Extension (Manifest V3) |

### Kafemi — internet cafe management system
A POS and management panel for internet cafe owners, paired with a real-time 3D virtual shop. Every action (opening a table, adding a product, taking a payment) is pushed over WebSocket to both the panel and the 3D world at the same time.
- Tables (PC / PlayStation / private room) — live per-second timers, add products, transfer a session
- Checkout — cash / card / mixed payments, change calculation, shift opening and closing with cash reconciliation
- Inventory — automatic stock deduction, live low-stock alerts, end-of-day counts
- Staff with 20 separate permissions, checked on the server for every action
- Audit log — tamper-evident records chained with SHA-256 hashes
- 3D shop — Sims-style room building (walls, doors, table placement), customer and staff avatars
- Reports — revenue trends, hourly load, best sellers, staff performance

*Next.js 16 (TypeScript) · Node.js · Socket.IO · PostgreSQL 18 · Prisma · React Three Fiber (three.js) · react-konva · Tailwind CSS · Recharts · Zustand · TanStack Query*

### Aztik — TikTok LIVE interaction system
A Tikfinity-style system: viewer gifts, comments, likes and follows on a TikTok LIVE stream are captured in real time and turned into automatic reactions on stream — on-screen alerts, sounds, in-game events. The streamer configures which viewer action triggers what.

### gca — Discord bot
Ticket system, admin XP and leveling, registration, story submissions, status and permission management.
*Node.js · discord.js · SQLite*

### azpd-discord-bot
Bot for a Discord server.
*Node.js · discord.js*

### bota — Telegram bot
Telegram bot backed by a SQL database.
*Python · SQL*

### store — portfolio and services website
Responsive website with animations.
*HTML · CSS · JavaScript*

### Tiktok — landing page
Single-page project deployed on Vercel.
*HTML · CSS · JavaScript · Vercel*

---

## Skills

**Languages:** JavaScript, TypeScript, Python, SQL (PostgreSQL, PL/pgSQL), HTML, CSS, Bash

**Backend and databases:** Supabase, PostgreSQL, Prisma, Socket.IO, Deno, Node.js, Flask, SQLite, REST and RPC APIs, Realtime / WebSocket

**AI:** Google Gemini (LLMs, function calling, speech-to-text), Replicate, OpenCV, AI-agent-assisted development

**Automation:** Playwright, web scrapers, Discord and Telegram bots, Chrome extensions, WhatsApp integration

**DevOps:** Linux VPS, Docker, nginx, systemd, cron, Cloudflare (CDN, R2, DNS), Vercel, Git / GitHub

**Frontend:** Next.js, React, React Three Fiber (3D), Tailwind CSS, responsive design, maps (Leaflet, MapLibre), animation, multilingual UI, PWA
