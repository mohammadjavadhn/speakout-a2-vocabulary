# Speakout 3rd Edition A2 — Interactive Vocabulary Companion

An offline-compatible, mobile-first HTML5 vocabulary study and practice web application for **Speakout 3rd Edition (A2)**, built for smartphones, tablets, and classroom browsers.

**Live App:** `https://mohammadjavadhn.github.io/speakout-a2-vocabulary/`

---

## Features

### 📖 Learn Mode
- **Complete 606-Item A2 Curriculum:** Covers **Lead-in** and **Units 1–8** (40 topics), organized by **Main Lesson** (229) and **Vocabulary Bank (`VB`)** (377).
- **Smart A2 Filters:** Filter by **Main** / **VB**, **Collocations** (39), **Time & Dates** (97), **Phrasal Verbs** (7), **Phrases** (91), and **Single Words** (372), plus instant search across English, Persian, definitions, topics, and page numbers.
- **Custom Visual Cards:** Live colour swatches (`Lead-in VB Colours`), country flags (`Nationalities & Countries`), bold numeral/ordinal/clock badges (`Numbers 1–100`, `4A VB dates`, `4B VB numbers`, `5C VB saying the time`), and clean dialogue cards (`3C social phrases`, `5C excuses`).
- **Dual-Accent Audio + Slow Mode:** UK/US accent switch, normal (`🔊`) and **0.75× slow** (`🐢`) playback, and click-to-listen example sentences.
- **Tap-to-Reveal Persian (`فا`):** English-first cards with Persian translations plus a header toggle to keep Persian always visible.
- **Zero-Login Progress:** Save `⭐ Tricky` words and `✓ Mastered` progress locally on your device (`localStorage`).

### ⚡ Practice Arena
- **🃏 Flashcards:** 3D tap-to-flip cards with audio on front and back; cycle *Still Learning* cards back into the deck or mark *Know It*.
- **🎧 Listen & Tap:** Auto-playing audio recognition drills—ideal for numbers, ordinal dates (*23rd*), decimals (*2.46*), and spoken clock times (*twenty-five to five*).
- **📝 Context Gap-Fill:** Complete real A2 example sentences with optional English and Persian hints.
- **🔗 Smart A2 Pair Match:** Adapts by unit with **Countries ↔ Nationalities** (Lead-in), **Opposites** (U3 & U6), **Ordinal Dates & Big Numbers** (U4), **Spoken ↔ Digital Time** (U5), **Phrasal Verbs ↔ Meanings** (U7), **Hotel Phrases Builder** (U8), **Verb + Phrase Builder**, and **English ↔ فارسی**.

### 🏆 Unit Check Quiz
- **10- or 15-Question Assessments:** Mixes Listening, Meaning, and Context Gap-Fill across Lead-in, Units 1–8, plus dedicated **Collocations** and **Time & Dates** sets.
- **Review & Telegram Score Sharing:** Lists missed words for 1-tap saving to `⭐ Tricky` and generates a formatted score card ready to send on Telegram.

---

## Dataset Summary

| Unit | Total | Main | VB | Collocations | Phrasal Verbs | Time & Dates | Phrases | Topics |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Lead-in** | 102 | 0 | 102 | 0 | 0 | 7 | 0 | 6 |
| **Unit 1** | 91 | 37 | 54 | 0 | 0 | 22 | 24 | 6 |
| **Unit 2** | 62 | 33 | 29 | 12 | 0 | 0 | 1 | 3 |
| **Unit 3** | 52 | 35 | 17 | 0 | 0 | 0 | 5 | 3 |
| **Unit 4** | 100 | 13 | 87 | 0 | 0 | 49 | 0 | 6 |
| **Unit 5** | 39 | 26 | 13 | 12 | 0 | 19 | 8 | 4 |
| **Unit 6** | 79 | 33 | 46 | 15 | 0 | 0 | 7 | 4 |
| **Unit 7** | 35 | 22 | 13 | 0 | 7 | 0 | 22 | 4 |
| **Unit 8** | 46 | 30 | 16 | 0 | 0 | 0 | 24 | 4 |
| **TOTAL** | **606** | **229** | **377** | **39** | **7** | **97** | **91** | **40** |

---

## Repository Structure

```text
├── index.html                        # Single-file HTML5/CSS3/JS web application (606 entries embedded)
├── SO3_A2_Wordlist_Enriched.xlsx     # Cleaned & enriched dataset with Persian translations, chart & changelog
└── README.md                         # Project documentation
```

---

## Deployment

No build tools or external assets required:

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**, select `main` branch (`/ (root)`), and click **Save**.
3. Share the live GitHub Pages URL with your A2 students.

---

Made with ♥️ by **Teacher Hassani-Nejad** • [@MohammadJavadH](https://t.me/MohammadJavadH)
