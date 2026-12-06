# UPPSC RO/ARO Master
> **Complete Review Officer & Assistant Review Officer Preparation System (2026 Official Pattern)**  
> *समीक्षा अधिकारी एवं सहायक समीक्षा अधिकारी संपूर्ण डिजिटल तैयारी प्रणाली*

🌐 **Live Website:** [https://raghavendra-exp.github.io/uppsc-ro-aro-master/](https://raghavendra-exp.github.io/uppsc-ro-aro-master/)

---

## 🏆 Project Vision & Philosophy

**"Prepare smarter. Practice deeper. Write better."**

**UPPSC RO/ARO Master** is a bilingual (Hindi + English), textbook-grade competitive-examination platform aligned with the official **UPPSC Advt. No. A-4/E-1/2026** (501 Vacancies, 800-Mark Conventional Mains Pattern).

$$\text{ZERO} \longrightarrow \text{FOUNDATION} \longrightarrow \text{MASTER BOOK} \longrightarrow \text{PRACTICE} \longrightarrow \text{PYQ} \longrightarrow \text{MAINS} \longrightarrow \text{DRAFTING} \longrightarrow \text{TYPING} \longrightarrow \text{ESSAY} \longrightarrow \text{REVISION}$$

---

## 🚀 Key Features

### 1. Official 2026 Syllabus & Notification Center (`Advt No. A-4/E-1/2026`)
- Structured under `/src/data/exams/ro-aro/`:
  - `ro-aro-2026.json` (**CURRENT** Official 800-Mark Conventional Pattern, 501 Vacancies)
  - `ro-aro-2023.json` (**ARCHIVED** 400-Mark Pattern for Side-by-Side Comparison)
  - `ro-aro-current.json` (Active Version Pointer & Verified Timestamp)
- Complete department-wise vacancy breakdown (RO/ARO Secretariat, UPPSC, Board of Revenue, Advocate General), CM Fellowship weightage rules, UP Anti-Cheat Act 2024 provisions, and **2026 Current Affairs Dossier + Interactive MCQs**.

### 2. Master Book — 18 Textbook-Grade Study Chapters (`src/data/tutorials.json`)
- Comprehensive chapters synthesized from standard texts (M. Laxmikanth, Spectrum, Bipin Chandra, Nitin Singhania, G.C. Leong, Shankar IAS, Lexicon Ethics, Aditya/Arihant Hindi, UP Special):
  - Indian Polity, Constituent Assembly & UP Panchayati Raj / Governance Institutions
  - Indian History (Ancient, Medieval, 1857 Revolt & National Movement) + Art, Culture & UP Heritage
  - Geography (India, World & Disaster Management / UP Vulnerability)
  - Indian Economy, Budget, RBI & Agriculture
  - Ecology, Biodiversity & Environmental Legislation
  - General Science (Physics, Chemistry, Biology)
  - **Ethics, Integrity & Human Values in Civil Administration (GS-II)**
  - **General Hindi Grammar (30-Chapter Synthesis)** & **Central Hindi Directorate Manak Vyakaran**

### 3. Preliminary Examination Engine (200 Questions / 200 Marks)
- **Paper I: General Studies (140 Questions / 140 Marks / 120 Mins)** — 1/3 (`0.33`) negative marking.
- **Paper II: General Hindi (60 Questions / 60 Marks / 60 Mins)** — Antonyms, Sentence & Spelling Correction, One-Word Substitution, Tatsam-Tadbhav, Adjectives, Synonyms.

### 4. Mains Examination Engine (800 Marks Conventional • 4 Papers $\times$ 200 Marks)
- **Paper I: General Studies – I (200 Marks):** 10 Short (8M / 75w) + 10 Long (12M / 125w) descriptive questions with model answers and rubrics.
- **Paper II: General Studies – II (200 Marks):** Polity, Governance, Economy, Agriculture, Ethics & Integrity descriptive questions.
- **Paper III: General Hindi & Official Drafting Lab (200 Marks):**
  - **10 Official Correspondence Formats:** Official Letter, D.O. Letter, Office Memorandum, Circular, Tabular Précis, Office Order, Reminder, Notification/Press Release, Secretariat Noting, and Administrative Enquiry Report.
  - **Central Hindi Directorate Manak Vyakaran Tab:** 10 foundational orthography rules + 40 high-frequency UPPSC spelling traps.
  - **Rule-based Drafting Simulator**, Administrative Terminology, Idioms, and Computer Knowledge.
- **Paper IV: Hindi Essay Lab (200 Marks):**
  - **2 Mandatory Essays:** Section 1 (80 Marks / 800 Words) + Section 2 (120 Marks / 1200 Words).
  - **20 Expected Essays with Full Model Exemplars**, PESTLE blueprints, quotations, UP perspective, copy tool, live word counter, and countdown timer.

### 5. ARO Computer Typing Simulator (`Kruti Dev 010` & `Mangal Inscript`)
- Embedded web font `Kruti_Dev_010.ttf` (Remington Typewriter layout) and `Mangal` (Inscript Unicode layout).
- Official **5-minute countdown timer**, Gross/Net WPM, Accuracy %, Backspace counter, on-screen virtual keyboard guide, and official **25 WPM (Hindi) / 30 WPM (English)** qualification badge.

### 6. 1,051+ Practice Bank, PYQs (2010–2023), Mock Mocks & Spaced Revision
- Timed full-length mock simulations with 0.33 negative marking.
- Error Notebook ("My Mistakes"), Spaced Repetition ($1, 3, 7, 15, 30$ days), Flashcards, and NCERT Class 6–12 + Standard Book Mapping.

---

## 🛠 Tech Stack

- **Frontend**: React 18 + TypeScript + Vite 6
- **Styling**: Tailwind CSS (Dark/Light mode, Kruti Dev 010 + Noto Sans Devanagari fonts)
- **State & Persistence**: Client-Side React Context + `localStorage` (Zero backend, offline-friendly)
- **Deployment**: GitHub Pages via GitHub Actions (Node 22)

---

## 📦 Local Development

```bash
# 1. Clone the repository
git clone https://github.com/raghavendra-exp/uppsc-ro-aro-master.git
cd uppsc-ro-aro-master

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev

# 4. Run typecheck and production build
npm run typecheck
npm run build
```

---

## 🌐 Automated Workflows
- `.github/workflows/deploy.yml`: Automatically runs `npm run build` and deploys `./dist` to GitHub Pages on pushes to `main`.
- `.github/workflows/update-current-affairs.yml`: Scheduled daily workflow running `scripts/refresh-current-affairs.js`.
