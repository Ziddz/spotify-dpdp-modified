<div align="center">

# 🎧 Spotify Privacy Center — DPDP Consent Prototype

### A fully interactive concept for what consent, data rights, and children's protection could look like inside Spotify — designed around India's Digital Personal Data Protection Act, 2023.

![Made with HTML/CSS/JS](https://img.shields.io/badge/built%20with-HTML%2FCSS%2FJS-1ED760?style=for-the-badge&logo=htmx&logoColor=white)
![DPDP Aligned](https://img.shields.io/badge/DPDP%202023-aligned-5B4B8A?style=for-the-badge)
![Status](https://img.shields.io/badge/status-prototype-orange?style=for-the-badge)
![No Backend](https://img.shields.io/badge/backend-none%20%E2%80%94%20fully%20client--side-black?style=for-the-badge)

**[🔗 Live Demo](#)** &nbsp;·&nbsp; **[📖 Read the case study](#)** &nbsp;·&nbsp; **[🐛 Report an issue](../../issues)**

</div>

<br/>

## 🎥 Demo

![Privacy Center walkthrough](docs/demo.gif)

> **Note:** replace `docs/demo.gif` above with your own recording — see [Adding your own demo GIF](#-adding-your-own-demo-gif) below. Until then, this line will just show a broken image icon, which is fine to leave out if you skip recording one.

<br/>

## 📋 Table of Contents

- [Why this exists](#-why-this-exists)
- [What's inside](#-whats-inside)
- [Try it yourself](#-try-it-yourself)
- [Tech stack](#-tech-stack)
- [Project structure](#-project-structure)
- [Adding your own demo GIF](#-adding-your-own-demo-gif)
- [Disclaimer](#-disclaimer)

<br/>

## 🧠 Why this exists

Most consumer apps bundle location, ad personalization, and data-sharing permissions into a single vague OS prompt — no notice, no granular control, and no easy way to withdraw consent later. India's **DPDP Act, 2023** requires something better: clear purpose, specific consent, the right to access/correct/erase your data, and stronger protection for children.

This prototype reimagines Spotify's Settings as a single **Privacy Center** that takes those requirements seriously — without turning the app into a legal document.

<br/>

## ✨ What's inside

| Feature | What it demonstrates |
|---|---|
| 📍 **Location-based recommendations toggle** | Signal-level consent with a full confirmation modal, and recommendations that visibly switch between *local* and *global* charts based on your choice |
| 📢 **Personalized ads & third-party sharing toggles** | Lower-stakes settings get lower-friction confirmation (toast, not a modal) — a deliberate UX trade-off, not an oversight |
| 📂 **Data Rights portal** | Self-service **Download**, **Correct**, and **Delete** flows, each with a live request tracker and status badges (Processing → Completed) |
| 👨‍👩‍👧 **Verifiable parental consent (demo switcher)** | Flip the "Demo: Adult / Teen account" switch in the top bar to see how a parent-managed teen account locks tracking and ads off by default |
| 🎨 **Spotify-accurate UI** | Built from scratch in HTML/CSS/JS to closely match Spotify's real layout, spacing, and typography |

<br/>

## 🚀 Try it yourself

**Option 1 — Live link (recommended)**
Once GitHub Pages is enabled for this repo, it'll be live at:
```
https://<your-username>.github.io/<repo-name>/
```

**Option 2 — Run locally**
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
open index.html   # macOS
# or just double-click index.html in Finder/Explorer
```

No build step, no dependencies, no server required — it's a single static HTML file.

<br/>

## 🛠 Tech stack

- **HTML5 + CSS3** — hand-built layout, no framework
- **Vanilla JavaScript** — view routing, modal logic, and state, all dependency-free
- Zero backend, zero build tools — open the file and it works

<br/>

## 📁 Project structure

```
.
├── index.html      # the entire prototype — UI, styles, and logic
├── README.md       # you are here
└── docs/
    └── demo.gif    # optional walkthrough recording (add your own)
```

<br/>

## 🎬 Adding your own demo GIF

A quick before-you-submit checklist:

1. Record a 15–30 second walkthrough: Home → Settings → Privacy → toggle location → confirm modal → toast → home page updates → try the Teen persona switch.
2. Use a free screen recorder:
   - **Mac:** [Kap](https://getkap.co/) (free, exports straight to GIF)
   - **Windows:** [ScreenToGif](https://www.screentogif.com/) (free)
   - **Either OS:** [LICEcap](https://www.cockos.com/licecap/) (tiny, free, dead simple)
3. Save the file as `demo.gif` inside a `docs/` folder in this repo.
4. Commit it — the image in the Demo section above will render automatically once the path matches.

Keep it under ~10MB so it loads quickly on GitHub.

<br/>

## ⚠️ Disclaimer

This is an independent, unofficial concept prototype built for a product management case study. It is **not affiliated with, endorsed by, or built using any proprietary assets from Spotify AB**. All UI elements are recreated from scratch for demonstration purposes only. Not intended for production or commercial use.

<br/>

<div align="center">

Built as part of a product thinking case study on DPDP-compliant consent design 🇮🇳

</div>
