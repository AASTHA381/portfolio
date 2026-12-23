# 🧭 Aastha Saini — Product Portfolio

**Analytical Product Manager building with AI.** I take real problems from 0→1 — research, spec, design, build, deploy — and document the product decisions to match. Below are 16 product builds, each with source code and a **PRD / decision memo** covering the problem, user, mechanism, roadmap and trade-offs.

> Every project links to **code** and its **PRD / decision memo** where applicable, plus live demos for hosted builds.

## AI product judgement

- **8 generative-AI & RAG builds:** Saathi Bol (deterministic triage + guarded Hindi Q&A & vision), Echo (Whisper + citation-verified RAG), Semantic Cache + Router (−37% RAG LLM cost, 0 wrong hits), Interview Coach (evidence rubric + Vision OCR), GhostCue (voice-sync teleprompter + grounded interview co-pilot), SmartCart, LinkVault and AskDocs.
- **2 predictive & on-device ML builds:** Sentinel (dual Gradient Boosting models for travel fraud + policy guardrails + entity graph) and DayFlow (TensorFlow.js / MobileNet photo-to-dismiss alarm; rule-based sleep engine).
- **6 deterministic products:** Swiggy Campus Run (scheduled gate-hub batching + Swiggy Food MCP), TeamMatch, YatraYatri, FoodMatch, ClassTrack and PM Study Planner.

The principle is simple: use AI where it creates enough user value to justify its uncertainty, cost and failure modes—not because it is fashionable.

## 🎛️ Layout modes

The whole portfolio can be re-skinned into two themed layouts from the sidebar picker or with a link: `?mode=youtube` or `?mode=mario`. The mode is applied in place by `index.html` (CSS variables and a `data-mode` attribute on `<html>`), so all sections stay live. The Mario mode opens **Super Aastha**, a playable side-scroller (`assets/super-aastha.js` + `assets/super-aastha.css`) where you play as Aastha. Six worlds mirror the page sections (Positioning, AI judgement, Product board, Evidence, Operating model, Next problem): ? blocks and bricks reveal positioning, roles and operating principles; enemies are problems tackled in each role (for example, 55 bugs & feature gaps surfaced at TradeIndia, or −60% manual reporting cost at HCLTech); power-ups are the three AI patterns and grant abilities (extra hit, double jump, turbo); each of the nine pipes opens that project's decision file from the same data as the Product decision board; 13 coins are the listed skills; and the flag ends on a Course Clear screen with contact links. Every card reuses text from the page. Controls: ← → move, ↑/Space jump, ↓ enter pipe, P pause, M map, Esc classic view; phones get an on-screen D-pad. A title screen offers Play, a world-map fast-travel and Classic view, which keeps the original scroll-driven Mario page (HUD, walking hero and milestone popups); the ▶ PLAY button in its HUD reopens the game. Its characters are original pixel art, not Nintendo artwork. The YouTube mode converts the whole page into a video watch page: the About section becomes a dark player hero with the title, channel row and Hire me, Résumé, Email and LinkedIn pills; the right column shows a "Chapters" list with timestamps that link to each section and highlight as you scroll, followed by the "Up next" list with thumbnails; and the case studies sit on a thumbnail shelf. It uses original styling only, with no YouTube logo or wordmark. The layouts are tuned for desktop screens.

---

## 🎮 Portfolio surprise

The portfolio includes **Pixel's Recharge Run**, a procedural Three.js endless runner launched from the bottom-right surprise button. The robot, obstacles and pickups are built from Three.js geometry, so the game has no third-party model or texture assets. Three.js is MIT-licensed; implementation patterns were reviewed against the official Three.js game manual example (BSD) and controls example (MIT), both linked in the game's open-source notes.

---

## ⭐ Featured

### 🛍️ SmartCart — *Should I buy this?*
An AI decision assistant that reasons over your real budget, spending & goals to give an objective **Buy / Wait / Don't buy** — not just a price.

<a href="https://aastha381.github.io/SmartCart/"><img src="https://raw.githubusercontent.com/AASTHA381/SmartCart/main/docs/screenshots/01-landing.png" width="640" alt="SmartCart"></a>

**Domain:** Consumer fintech / generative AI · **Stack:** Node + Express, Groq LLM, PWA
[🔗 Live](https://aastha381.github.io/SmartCart/) · [📄 PRD](https://github.com/AASTHA381/SmartCart/blob/main/docs/PRD.md) · [💻 Code](https://github.com/AASTHA381/SmartCart)

---

## 📦 All Projects

| Project | What it does | Domain | Links |
|---|---|---|---|
| **🩺 Saathi Bol** | Voice-first Hindi assistant for rural ASHA workers + Doctor/ANM portal, 458 offline audio clips & 72h outbreak radar | Rural health / Guarded AI | [Code](https://github.com/AASTHA381/SaathiBol) |
| **🎙️ Echo** | Turns customer interview recordings into citation-verified pain points, RICE/MoSCoW backlogs & PRDs | Product discovery / RAG | [Live](https://echo-voice-to-roadmap.vercel.app/) · [PRD](https://github.com/AASTHA381/echo-voice-to-roadmap/blob/main/PRD.md) · [Code](https://github.com/AASTHA381/echo-voice-to-roadmap) |
| **🛡️ Sentinel** | Explainable travel-booking risk workbench for payment fraud & inventory abuse (dual Gradient Boosting + entity graph) | Fintech / Explainable ML | [Live](https://aastha381.github.io/sentinel-travel-risk-lab/) · [PRD](https://github.com/AASTHA381/sentinel-travel-risk-lab/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/sentinel-travel-risk-lab) |
| **⚡ Semantic Cache + Router** | RAG cost layer with grey-zone verifier, cost-aware router & hybrid search (−37% LLM cost, 0 wrong hits) | AI infra / RAG | [Decision Memo](https://github.com/AASTHA381/semantic-cache-router/blob/main/DECISION_MEMO.md) · [Code](https://github.com/AASTHA381/semantic-cache-router) |
| **🛵 Swiggy Campus Run** | Scheduled campus gate-hub batch ordering, UPI Hold pooling, Delivery Partner view & live Swiggy Food MCP | Consumer ops / Marketplace | [Live](https://swiggy-campus-run.vercel.app/) · [Code](https://github.com/AASTHA381/swiggy-campus-run) |
| **👻 GhostCue** | Capture-invisible Electron webcam teleprompter with voice-sync scrolling, HDMI mirror safety & AI interview co-pilot | Desktop / On-device speech | [PRD](https://github.com/AASTHA381/GhostCue/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/GhostCue) |
| **🎯 Interview Coach** | Evidence-scored AI interview coach (macOS Electron + VS Code agent mode) with Vision OCR & self-assessment gap tracking | Career tooling / AI | [Code](https://github.com/AASTHA381/interview-coach) |
| **🛍️ SmartCart** | AI "should I buy this?" verdict over your budget & goals | Consumer fintech / AI | [Live](https://aastha381.github.io/SmartCart/) · [PRD](https://github.com/AASTHA381/SmartCart/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/SmartCart) |
| **🤝 TeamMatch** | Fit-ranked teammate matching for MBA group projects | Edu marketplace | [Live](https://aastha381.github.io/TeamMatch/) · [PRD](https://github.com/AASTHA381/TeamMatch/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/TeamMatch) |
| **🌙 DayFlow** | Sleep planner that builds bedtime around class, gym & tasks | Health / productivity | [Live](https://aastha381.github.io/DayFlow-Sleep-Planner/) · [PRD](https://github.com/AASTHA381/DayFlow-Sleep-Planner/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/DayFlow-Sleep-Planner) |
| **📚 ClassTrack** | Attendance tracker showing "safe skips left" per subject | Consumer utility | [Live](https://aastha381.github.io/Attendence-Tracker-App/) · [PRD](https://github.com/AASTHA381/Attendence-Tracker-App/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/Attendence-Tracker-App) |
| **🔗 LinkVault** | Chrome extension: save links/docs with AI summaries | Productivity / KM | [PRD](https://github.com/AASTHA381/link-vault-extension/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/link-vault-extension) |
| **🍛 FoodMatch** | Tinder-style group restaurant matcher, first match wins | Social / real-time | [Live](https://aastha381.github.io/tinder-style-restaurant-matcher/) · [PRD](https://github.com/AASTHA381/tinder-style-restaurant-matcher/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/tinder-style-restaurant-matcher) |
| **🏔️ YatraYatri** | Live investment planner for a trek-tourism founder (real client) | B2B / SMB tool | [Live](https://aastha381.github.io/yatrayatri-planner/) · [PRD](https://github.com/AASTHA381/yatrayatri-planner/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/yatrayatri-planner) |
| **🎯 PM Study Planner** | Flexible daily study planner with streaks & progress grids | Habit / learning | [Live](https://aastha381.github.io/pm-study-planner/pm-tracker.html) · [PRD](https://github.com/AASTHA381/pm-study-planner/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/pm-study-planner) |
| **📄 AskDocs** | Private "ask my PDF" RAG assistant with local MiniLM embeddings, FAISS retrieval & cited passages | Knowledge tool / RAG | [PRD](https://github.com/AASTHA381/pom-rag-chatbot/blob/main/docs/PRD.md) · [Code](https://github.com/AASTHA381/pom-rag-chatbot) |

---

## 🖼️ Gallery

| | | |
|:--:|:--:|:--:|
| [<img src="https://raw.githubusercontent.com/AASTHA381/TeamMatch/main/docs/screenshots/01-signin.png" width="240" alt="TeamMatch">](https://aastha381.github.io/TeamMatch/)<br>**🤝 TeamMatch** | [<img src="https://raw.githubusercontent.com/AASTHA381/DayFlow-Sleep-Planner/main/docs/screenshots/02-planner.png" width="240" alt="DayFlow">](https://aastha381.github.io/DayFlow-Sleep-Planner/)<br>**🌙 DayFlow** | [<img src="https://raw.githubusercontent.com/AASTHA381/Attendence-Tracker-App/main/docs/screenshots/01-dashboard.png" width="240" alt="ClassTrack">](https://aastha381.github.io/Attendence-Tracker-App/)<br>**📚 ClassTrack** |
| [<img src="https://raw.githubusercontent.com/AASTHA381/tinder-style-restaurant-matcher/main/docs/screenshots/01-home.png" width="240" alt="FoodMatch">](https://aastha381.github.io/tinder-style-restaurant-matcher/)<br>**🍛 FoodMatch** | [<img src="https://raw.githubusercontent.com/AASTHA381/yatrayatri-planner/main/docs/screenshots/01-planner.png" width="240" alt="YatraYatri">](https://aastha381.github.io/yatrayatri-planner/)<br>**🏔️ YatraYatri** | [<img src="https://raw.githubusercontent.com/AASTHA381/pm-study-planner/main/docs/screenshots/01-today.png" width="240" alt="PM Study Planner">](https://aastha381.github.io/pm-study-planner/)<br>**🎯 PM Study Planner** |

---

## 🧠 How I work

- **Problem-first** — every project starts from a real, felt pain (mine, my batch's, or a client's) and a written problem hypothesis.
- **0→1 execution** — I research, define an MVP, design the flow, build it, and ship it live.
- **Ship pragmatically** — vanilla web + PWAs, Firebase/BaaS, a Node backend where a secret must stay server-side, free AI (Groq) where reasoning adds value.
- **Document like a PM** — each product has a PRD with personas, success metrics, flowcharts, roadmap and honest trade-offs.

## 🛠️ Themes across the portfolio
`Generative-AI products` · `On-device ML` · `Consumer fintech` · `Two-sided matching` · `Real-time multiplayer` · `Habit & productivity` · `Privacy-first, offline PWAs` · `Transparent deterministic systems`

---

<sub>Each PRD lives at <code>docs/PRD.md</code> inside its repository. Screenshots captured from the live apps.</sub>
