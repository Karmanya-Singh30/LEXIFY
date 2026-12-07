# LEXIFY

**AI-Powered Legal Document Simplification, Translation and Narration**

![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.5_Flash-orange)
![Genkit](https://img.shields.io/badge/Genkit-AI_Flows-yellow)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-shadcn%2Fui-38B2AC)

LEXIFY turns legal documents into something anyone can understand. Upload a contract, rental
agreement or notice and LEXIFY gives back a **plain-language summary**, explains **any clause you
select**, **translates** the summary into 12 languages and **reads it aloud**.

It was built with a Design Thinking process for tenants, students and small business owners who
sign documents they can't fully read, including people with low literacy or visual impairments.

<!-- TODO: add once deployed -->
**Live demo:** coming soon · **Code:** https://github.com/Karmanya-Singh30/LEXIFY

> **Academic prototype.** LEXIFY is a reading aid, not legal advice. AI output can be wrong;
> always check the original document and consult a lawyer for important decisions.

---

## Contents
- [Quick start](#quick-start)
- [Features](#features)
- [System architecture](#system-architecture)
- [AI flows](#ai-flows)
- [Tech stack](#tech-stack)
- [Setup](#setup)
- [How to use it](#how-to-use-it)
- [Design Thinking methodology](#design-thinking-methodology)
- [Challenges](#challenges)
- [Limitations](#limitations)
- [Project structure](#project-structure)
- [Future scope](#future-scope)
- [SDG contribution](#sdg-contribution)
- [Author](#author)

## Quick start
```bash
npm install
echo "GEMINI_API_KEY=your_key_here" > .env.local
npm run dev            # http://localhost:9002
```

## Features
| Implemented | Not implemented (out of scope) |
|---|---|
| Upload `.txt`, `.pdf`, `.jpg`, `.png` by click or drag and drop | `.docx` upload |
| PDF text extraction in the browser (pdf.js) | User accounts, saved history or a database |
| OCR for photos and scans of documents (Gemini vision) | Legal advice or jurisdiction-specific checks |
| Plain-language summary of key points and obligations | Clause categorization (planned) |
| Select any passage to get it explained in the context of the whole document | Offline use (needs the Gemini API) |
| Translate the summary into 12 languages, including 8 Indian languages | |
| Read the summary, an explanation or a translation aloud (Gemini TTS) | |
| Last 5 documents of the session one click away | |
| Light and dark mode (follows your system by default) | |

**Languages:** Hindi, Marathi, Gujarati, Bengali, Tamil, Telugu, Punjabi, Sanskrit, Spanish,
French, German, Japanese.

## System architecture

```mermaid
flowchart LR
    U[User] -->|upload| A[Next.js client<br/>decoder-page.tsx]
    A -->|.pdf| B[pdf.js<br/>in-browser text extraction]
    A -->|.jpg / .png| C[extractTextFromImage]
    B --> T[Document text]
    C --> T
    A -->|.txt| T
    T --> S[summarizeLegalDocument]
    T --> E[explainSpecificClause]
    S --> R[translateSummary]
    S --> V[textToSpeech]
    E --> V
    R --> V
    subgraph SA["Server actions: Genkit flows"]
      C
      S
      E
      R
      V
    end
    C & S & E & R --> G[(Gemini 2.5 Flash)]
    V --> H[(Gemini 2.5 Flash TTS)] --> W[WAV audio in the browser]
```

Every AI feature is a typed **Genkit flow** running as a Next.js server action, with Zod schemas for
its input and output. The API key stays on the server.

## AI flows
| Flow | File | Input → output |
|---|---|---|
| Summarize | `src/ai/flows/ai-summarize-legal-document.ts` | document text → plain-language summary of key points and obligations |
| Explain clause | `src/ai/flows/ai-explain-specific-clause.ts` | full document + selected clause → explanation in context |
| Translate | `src/ai/flows/ai-translate-summary.ts` | text + target language → translation |
| OCR | `src/ai/flows/ai-extract-text-from-image.ts` | image data URI → extracted text |
| Text-to-speech | `src/ai/flows/ai-text-to-speech.ts` | text → 24 kHz WAV audio (data URI) |

## Tech stack
| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router, Turbopack), React 18, TypeScript |
| UI | Tailwind CSS, shadcn/ui (Radix UI), lucide-react, next-themes |
| AI orchestration | Google Genkit |
| Models | Gemini 2.5 Flash (text, vision), Gemini 2.5 Flash Preview TTS |
| Documents | pdf.js |
| Validation | Zod |
| Deployment config | Firebase App Hosting (`apphosting.yaml`); a Dockerfile is included but untested |

## Setup

### 1. Requirements
- Node.js **18.18 or newer** (the project was developed on Node 20)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### 2. Install
```bash
git clone https://github.com/Karmanya-Singh30/LEXIFY.git
cd LEXIFY
npm install
```

### 3. Add your API key
Create `.env.local` in the project root:
```
GEMINI_API_KEY=your_key_here
```
The app stops with a clear error if the key is missing. `.env*` files are git-ignored.

### 4. Run
```bash
npm run dev          # development, http://localhost:9002
npm run build        # production build
npm start            # serve the build on $PORT (default 8080)
```

### 5. Test the AI flows on their own (optional)
The Genkit runner reads `.env`, not `.env.local`, so copy your key there first:
```bash
cp .env.local .env
npm run genkit:dev
```
Opens the Genkit developer UI, where you can run each flow with your own input and inspect the
trace.

## How to use it
1. **Upload** a document in the left panel.
2. Click **Analyze Document** to get a plain-language summary.
3. **Select any passage** in the document; LEXIFY switches to *Clause Explanation* and explains it.
4. Pick a language and **Translate** the summary.
5. Press the **speaker** button on a summary, explanation or translation to hear it.

## Design Thinking methodology
| Stage | What we did |
|---|---|
| Empathize | Interviewed tenants and small business owners who struggled with legal documents |
| Define | Identified legal language complexity as the core barrier |
| Ideate | Brainstormed simplification, translation and audio narration |
| Prototype | Built the AI-powered simplification platform |
| Test | Evaluated the prototype with users and refined it from their feedback |

**Tools used:** Empathy Mapping, How Might We questions, SCAMPER, Six Thinking Hats, Mind Mapping.

**User feedback:** testers responded well to the translation and audio features.
<!-- TODO: add the comprehension result here only with its method and sample size -->

## Challenges
- Simplifying without changing the legal meaning
- OCR errors on low-quality scans
- Keeping translations consistent across languages
- Designing an interface that works for low-literacy and visually impaired users

## Limitations
- AI summaries and explanations can be incomplete or wrong; they are not legal advice.
- The whole document is sent to the model, so very long documents may hit model limits.
- Scanned PDFs without a text layer are not OCR'd; upload them as images instead.
- No accounts or storage: documents live only in the browser session.
- Needs an internet connection and a Gemini API key.

## Project structure
```
LEXIFY/
├── src/
│   ├── ai/
│   │   ├── genkit.ts                # Genkit + Gemini configuration
│   │   ├── dev.ts                   # loads all flows for the Genkit dev UI
│   │   └── flows/                   # summarize, explain, translate, OCR, TTS
│   ├── app/                         # Next.js App Router (layout, page, styles)
│   ├── components/
│   │   ├── decoder-page.tsx         # upload, results, translation, audio
│   │   ├── main-layout.tsx          # sidebar "How it works" guide
│   │   └── ui/                      # shadcn/ui components
│   ├── hooks/                       # toast, mobile detection
│   └── lib/                         # utilities
├── docs/blueprint.md                # original design brief
├── Dockerfile
└── apphosting.yaml                  # Firebase App Hosting config
```

## Future scope
Backend and database for saved documents; automatic clause categorization (payment,
termination, liability); more languages; better simplification accuracy; a mobile app.

## SDG contribution
- **SDG 16: Peace, Justice and Strong Institutions:** makes legal documents easier to understand
  for people without legal training.
- **SDG 10: Reduced Inequalities:** translation and audio support people with low literacy,
  visual impairments or limited English.

These are potential contributions of an academic prototype, not measured impacts.

## Author
**Karmanya Singh** · B.Tech Artificial Intelligence and Machine Learning, Symbiosis Institute of
Technology, Pune · [GitHub](https://github.com/Karmanya-Singh30)
