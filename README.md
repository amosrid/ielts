# IELTS GO

An interactive, local-first web application for **IELTS Band 7.5+** preparation—combining a structured 14-stage grammar roadmap, a 3-part Speaking Coach with browser audio recording & TTS, an SM-2 + Feynman Vocabulary Bank, and a 4-in-1 Immersion & Synthesis Studio.

**Live Demo:** [ieltsgo.vercel.app](https://ieltsgo.vercel.app)

---

## Screenshots

### Focus Cockpit & Dual Theme (Dark & Light Mode)
![IELTS GO Focus Cockpit](docs/screenshots/01-dashboard.png)

### Core Modules Showcase

| IELTS Speaking Lab (Parts 1, 2 & 3) | Vocabulary Bank Pro (CEFR + SM-2 + Feynman) |
| :---: | :---: |
| ![Speaking Lab](docs/screenshots/02-speaking-lab.png) | ![Vocabulary Bank](docs/screenshots/03-vocab-bank.png) |

| Immersion & Synthesis Studio (4-Skill Cycle) | 5-Phase / 14-Stage Grammar Roadmap |
| :---: | :---: |
| ![Synthesis Studio](docs/screenshots/04-synthesis-lab.png) | ![Grammar Roadmap](docs/screenshots/05-roadmap.png) |

---

## Key Features

- **Focus Cockpit & Study Habit Tracking**
  - Unified progress dashboard tracking XP, level progression, daily study streaks, and stage mastery across 5 phases + Boss Arena.
  - Daily vocal affirmation ritual (*Suara Kilat* & *Focus Mode*) with Web Speech synthesis and deck management.
  - Dual **Dark (Deep Slate)** and **Light (Clean Academy)** themes, plus guarded Soft Reset & Factory Hard Reset (with optional API credential retention).
- **IELTS Speaking Coach & Acoustic Lab (Parts 1, 2 & 3)**
  - Dedicated workflows for **Part 1 (Guided Shadowing)**, **Part 2 (2-Minute Cue Card)**, and **Part 3 (Analytical Q&A)**.
  - In-browser audio recording (`MediaRecorder`), live waveform feedback, multi-accent TTS playback, audio download, and structured self-evaluation / Gemini AI prompt builders.
- **Vocabulary Bank Pro (CEFR + SM-2 + Feynman Recall)**
  - Auto-seeded starter pack with CEFR level tagging, IPA transcription, Indonesian phonetic guides, collocations, and Grid/Row views.
  - Combines **SM-2 Spaced Repetition** scheduling with active **Feynman Recall** mastery checks, filtering, and sorting.
- **Immersion & Synthesis Studio (4-in-1 Cognitive Loop)**
  - Multi-step practice pipeline integrating reading comprehension, synthesis writing, 3-tier breakdown, spontaneous speaking, script upgrading, and targeted re-speaking.
- **AI Glitch Lab & 14-Stage Grammar Roadmap**
  - Structured syntax progression from core SVO foundations to precision clauses and complex structures, complete with AI study prompts and practice drills.
- **Local-First Persistence & Optional Cloud Sync**
  - Runs completely offline/locally via `localStorage` with JSON backup export/import, plus optional device-linked cloud sync using your own Supabase project (no account/password sign-up required).

---

## Tech Stack

- **Frontend:** Semantic HTML5, Tailwind CSS, custom theme stylesheets (`css/theme.css`)
- **Application Logic:** Modular Vanilla JavaScript (`js/1-helpers.js` – `js/8-sync.js`) with zero build steps required
- **Browser APIs:** `MediaRecorder` / Web Audio API, Web Speech API (TTS), `localStorage`
- **Optional Integrations:** Google Gemini API (AI evaluation & generation), Supabase REST API (cross-device sync)
- **Testing:** Node.js built-in test runner (`node:test`) + DOM verification harness

---

## Architecture & Project Structure

```text
.
├── index.html                  # Main SPA shell & modals
├── css/
│   └── theme.css               # Dual Dark/Light theme styling
├── js/
│   ├── 1-helpers.js            # Shared utilities, audio/UI helpers
│   ├── 2-core.js               # State management, XP/streak, theme, hard reset
│   ├── 3-roadmap.js            # 5-phase / 14-stage grammar roadmap & Boss Arena
│   ├── 4-speaking.js           # Speaking Lab (Parts 1–3), recorder, TTS & prompts
│   ├── 5-vocab.js              # Vocabulary Bank, CEFR, SM-2 SRS & Feynman recall
│   ├── 6-affirmation.js        # Daily vocal affirmation ritual & deck manager
│   ├── 7-synthesis.js          # 4-in-1 Immersion & Synthesis Studio
│   └── 8-sync.js               # Supabase pairing & JSON backup/restore
├── docs/
│   ├── screenshots/            # UI showcase screenshots
│   └── testing/                # TDD evidence reports
├── tests/
│   └── speaking-restructure.test.js
└── gan-harness/
    └── verify_vocab.js
```

---

## Run Locally & Test

### 1. Run the App
Clone the repository and open `index.html` in any modern browser (or serve with a static server):

```bash
git clone https://github.com/amosrid/ielts.git
cd ielts
npx serve .
```

> **Note:** Allow microphone access in your browser to use the Speaking Recorder and vocal drills. Optional AI and cloud-sync features require your own API key / Supabase setup; see [the cloud-sync setup guide](CLOUD_SYNC_SETUP_GUIDE.md).

### 2. Run Automated Tests
Requires Node.js (v20+):

```bash
node --test tests/speaking-restructure.test.js
node gan-harness/verify_vocab.js
```

---

## Documentation

- [Cloud Sync Setup Guide (Supabase)](CLOUD_SYNC_SETUP_GUIDE.md)
- [Speaking Lab Restructure TDD Report](docs/testing/speaking-restructure.tdd.md)
- [Speaking Lab Test Suite](tests/speaking-restructure.test.js)
