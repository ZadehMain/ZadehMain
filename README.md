<div align="center">

<h1>Khalid Isazade</h1>

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=2800&pause=900&color=10B981&center=true&vCenter=true&width=560&height=36&lines=Full-stack+Developer;AI+Integration+%C2%B7+Automation;Building+products+people+use" alt="Full-stack Developer · AI Integration · Automation" />

<p>
  <b>Full-stack developer</b> who ships products end to end:<br/>
  database and backend, interfaces, AI features and the servers they run on.
</p>

<p>
  <a href="https://tezbaza.az"><img src="https://img.shields.io/badge/Live-tezbaza.az-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="tezbaza.az"/></a>
  <a href="https://github.com/ZadehMain"><img src="https://img.shields.io/badge/GitHub-ZadehMain-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://img.shields.io/badge/Languages-AZ%20%C2%B7%20TR%20%C2%B7%20EN%20%C2%B7%20RU-6366F1?style=for-the-badge" alt="Languages"/>
</p>

</div>

---

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,python,html,css,nextjs,react,threejs,tailwind,nodejs,deno,postgres,prisma,supabase,sqlite,flask&perline=8" alt="Languages and frameworks"/>
<br/><br/>
<img src="https://skillicons.dev/icons?i=docker,nginx,linux,bash,cloudflare,vercel,git,github,discord,vscode&perline=10" alt="Tools and infrastructure"/>

<br/><br/>

![Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Replicate](https://img.shields.io/badge/Replicate-000000?style=flat-square&logo=replicate&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare%20R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Chrome Extensions](https://img.shields.io/badge/Chrome%20Extensions-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet%20%C2%B7%20MapLibre-199900?style=flat-square&logo=leaflet&logoColor=white)

</div>

---

## Featured work

### TezBaza &nbsp;·&nbsp; [tezbaza.az](https://tezbaza.az)
**Real estate listings platform for Baku.** Collects listings from 11 sites, merges duplicates and serves them to agents in one live dashboard.

<table>
  <tr>
    <td align="center"><b>249K+</b><br/><sub>listings</sub></td>
    <td align="center"><b>~6,000</b><br/><sub>new per day</sub></td>
    <td align="center"><b>11</b><br/><sub>sources</sub></td>
    <td align="center"><b>3</b><br/><sub>languages</sub></td>
  </tr>
</table>

| Feature | How it works |
|---|---|
| **AI assistant** | Text or voice questions; searches listings, applies filters, shows clients (Gemini function calling, speech-to-text) |
| **AI client matching** | Alerts agents when a new listing fits a client's request |
| **Search by photo** | Finds the same property across every site (perceptual hashing + Google Lens) |
| **Watermark removal** | Strips other sites' logos from photos with an inpainting model (LaMa) |
| **Live map** | Schematic, satellite and 3D views; draw an area to search inside it |
| **Browser extensions** | One-click cross-posting and WhatsApp integration (Manifest V3) |

<sub><b>Stack:</b> self-hosted Supabase (PostgreSQL 17, Auth, Realtime, Edge Functions on Deno/TypeScript, pg_cron) · Python + Playwright scrapers · Cloudflare R2 + CDN · Docker · nginx · systemd · Linux VPS</sub>

<br/>

### Kafemi
**Internet cafe management system with a real-time 3D shop.** Every action — opening a table, adding a product, taking a payment — is pushed over WebSocket to both the POS panel and the 3D world at once.

- Per-second table timers for PC, PlayStation and private rooms
- Checkout with cash / card / mixed payments and shift cash reconciliation
- Inventory with automatic stock deduction and live low-stock alerts
- 20 granular staff permissions, enforced server-side on every action
- Tamper-evident audit log chained with SHA-256 hashes
- Sims-style room builder with customer and staff avatars

<sub><b>Stack:</b> Next.js 16 · TypeScript · Socket.IO · PostgreSQL 18 · Prisma · React Three Fiber · react-konva · Tailwind CSS · Recharts · Zustand · TanStack Query</sub>

<br/>

### Aztik
**TikTok LIVE interaction system** in the spirit of Tikfinity. Viewer gifts, comments, likes and follows are captured in real time and turned into on-stream reactions: alerts, sounds and in-game events, all configured by the streamer.

---

## More projects

| Project | What it is | Stack |
|---|---|---|
| [**gca**](https://github.com/ZadehMain/gca) | Discord bot with tickets, admin XP & leveling, registration, stories and permissions | Node.js · discord.js · SQLite |
| **azpd-discord-bot** | Custom bot for a Discord community | Node.js · discord.js |
| [**bota**](https://github.com/ZadehMain/bota) | Telegram bot backed by a SQL database | Python · SQL |
| [**store**](https://github.com/ZadehMain/store) | Responsive portfolio and services website | HTML · CSS · JavaScript |
| [**Tiktok**](https://github.com/ZadehMain/Tiktok) | Single-page landing deployed on Vercel | HTML · CSS · JS · Vercel |

---

## What I work with

```text
AI          Gemini (LLMs, function calling, speech-to-text) · Replicate · OpenCV · agent-assisted development
Backend     Supabase · PostgreSQL · Prisma · Deno · Node.js · Flask · Socket.IO · REST / RPC · WebSocket
Frontend    Next.js · React · React Three Fiber · Tailwind CSS · Leaflet / MapLibre · PWA · i18n
Automation  Playwright scrapers · Discord & Telegram bots · Chrome extensions · WhatsApp integration
DevOps      Linux VPS · Docker · nginx · systemd · cron · Cloudflare (CDN, R2, DNS) · Vercel · Git
```

---

<div align="center">

<img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ZadehMain&theme=tokyonight" alt="GitHub stats"/>
<img height="160" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ZadehMain&theme=tokyonight" alt="Top languages"/>

<br/>

<sub>Open to collaboration, hackathons and freelance work.</sub>

</div>
