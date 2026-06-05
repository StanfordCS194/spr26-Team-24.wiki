# Welcome to the Nexa Wiki!

<!-- Insert team logo here -->

**Team Name:** Nexa

**Team Logo:** <p align="center">
  <img src="nexalogo.png" alt="Nexa Team Logo" width="200">
</p>

**Theme Music:**  "Awake" — Tycho. This was filled for grading purposes. Then Mona changed groups, so team can decide on different music.

---

## 🎥 Promo Video

[![Watch the Nexa promo video](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/poster.png)](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/Nexa_Promo.mp4)

▶️ **[Watch / download the Nexa promo (MP4 · ~2:38)](https://raw.githubusercontent.com/wiki/StanfordCS194/spr26-Team-24/Nexa_Promo.mp4)**

> A 2:38 product promo featuring all five team members, our mission and vision, and a walkthrough of the live web app.

---

## SYNOPSIS

Nexa is a mobile-first web app that simplifies reporting neighborhood issues to local government. Users submit a photo, voice note, or text description of a problem (e.g., a pothole, illegal dumping, vehicle emissions), and the system uses AI to classify the issue, determine the responsible agency based on GPS and jurisdictional data, and surface the official city 311 / Report-an-Issue page. Reports are stored in a personal dashboard with status tracking so users can follow up without starting from scratch.

---

## CURRENT BUILD — WHAT'S LIVE

The production app is deployed on Vercel and backed by Neon Postgres. The following features are implemented and working end-to-end:

| Feature | Description |
|---|---|
| **Report wizard** | Three-step flow: Describe → Review → Confirmed. Supports text, photo upload (drag & drop or camera), and GPS location detection. |
| **Multi-LLM AI classification** | Three providers (OpenAI GPT-4o-mini, Anthropic Claude 3.5 Haiku, Google Gemini 2.0 Flash) classify in parallel. A consensus engine picks the best answer. The review step shows a comparison panel with per-model latency and confidence. |
| **Address autocomplete** | Google Places suggestions as you type (falls back to Nominatim when no API key). Picking a suggestion sets both the address and GPS coordinates. |
| **Official city form lookup** | After classification, the review step shows the official city 311 / Report-an-Issue page for the user's location. Nexa never sends data to the external site. |
| **Dashboard** | Personal report history with status pills, category labels, timestamps, and two-step report deletion (owner-only, server-side auth). |
| **Auth** | Register, login, logout with JWT sessions. Session-aware navbar. |
| **PostHog telemetry** | Passive event tracking (`report_classified`, `report_submitted`) and session replays for measuring KPIs. |

**Tech stack:** Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · shadcn/ui · Prisma ORM · PostgreSQL (Neon) · Vercel · GitHub Actions CI

---

## COURSE DELIVERABLES

- [Midpoint User Testing Plan](Midpoint-User-Testing-Plan)
- [Measure for Success (OKRs / KPIs)](Measure-For-Success)
- [Customer Discovery Summary](Customer-Discovery-Summary)
- [PRD (Google Doc)](https://docs.google.com/document/d/1868IhA4hWVl3f8VSJsedoMMf4jTiWY4YOjsLvz5d7tw)

---
## TEAM MEMBERS

<table>
<tr>
<td align="center">
<img src="my_image_face.png" width="120" height="120" alt="Keith Tawe Vhurumuku"><br>
<b>Keith Tawe Vhurumuku</b>
</td>
<td align="center">
<img src="https://github.com/eliaschikwanda/eliaschikwanda.github.io/blob/main/assets/elias_chikwanda_prof_pic.png" width="120" height="50%" style="border-radius: 50%; object-fit: cover;"><br>
<b>Elias Chikwanda</b>
</td>
<td align="center">
<img src="https://github.com/user-attachments/assets/ab019d9b-cd16-4711-ae2c-734ea5ec511e" width="120" height="120" style="border-radius: 50%; object-fit: cover;"><br>
<b>Neil Shen</b>
</td>
<td align="center">
<img width="128" height="141" alt="Screenshot 2026-04-08 at 12 23 45 PM" src="https://github.com/user-attachments/assets/6b3e0ddb-2331-4d64-a32f-4f2133276e35">
<b>David Lu</b>
</td>
<td align="center">
<img src="profileimage.jpeg" width="120" height="120" style="border-radius: 50%; object-fit: cover;"><br>
<b>Sarah Hashash</b>
</td>
</tr>
</table>


## TEAM MEMBER MATRIX & CONTACT

| Member | Skills / Expertise | Personal Traits | Desired Growth | Gaps / Weaknesses | Email (@stanford.edu) |
| --- | --- | --- | --- | --- | --- |
| Keith Tawe Vhurumuku | Embedded Systems, FPGA/Digital Design, Computer Architecture, Full-Stack Web (Next.js/TypeScript), Verilog, C, Python, iOS Dev | Hardworking, Self-directed, Teaching-oriented | Intersection of hardware design and intelligent systems | AR/VR, UI/UX Design | tawekith@stanford.edu |
| Neil Shen| Front-end, product management| Team-oriented, hardworking | Working together to build an interesting project| Technical skills | neilshen@stanford.edu|
| Elias Chikwanda | Full Stack Web (Spring Boot, Angular, PostgreSQL, Docker) | detail-oriented, curious, collaborative | Distributed systems, scalable cloud architecture, and deeper ML/systems integration |  Limited experience with large-scale production deployment and frontend design | eliaschi@stanford.edu |
| David Lu | Full Stack (react js, postgresql, nosql) | Curious, Hard working, Collaborative | Need finding high quality product and building for value | limited experience with building production systems | davidlu7@stanford.edu |
| Sarah Hashash | Web Development, AI/ML | Self-driven, Hardworking, Collaborative | Building useful products and learning more about full-stack development | Frontend design, large-scale deployment | shashash@stanford.edu |

## AREAS OF EXPERTISE

- Embedded Systems & Hardware (bare-metal C, STM32, Raspberry Pi)
- FPGA / Digital Design (Verilog, pipelined CPU design)
- Computer Architecture
- Full-Stack Web Development (Next.js, TypeScript, React)
- iOS / Mobile Development
- Teaching & Technical Communication

## GAPS WE NEED TO FILL

- UI/UX Design
- GIS / Geospatial Data experience
- DevOps

## TEAM COMMUNICATION

- **Slack:** [Insert Slack link here](INSERT_LINK_HERE)
- **Email group:** [Insert team email or contact method here](mailto:INSERT_EMAIL_HERE)
- **Repository:** [spr26-Team-24](https://github.com/StanfordCS194/spr26-Team-24)
- **iMessage**: Group chat
