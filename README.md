# SmartDiag AI — Educational Health Symptom Analyzer

An AI-powered educational health symptom analyzer built with **Node.js**, **Express**, and **Google Gemini**.

> **Disclaimer:** This is an educational tool only. It does **not** provide medical diagnoses, treatment advice, or replace professional medical consultation.

## Tech Stack

| Layer     | Technology                             |
|-----------|----------------------------------------|
| Frontend  | HTML5, Tailwind CSS (CDN), Vanilla JS  |
| Backend   | Node.js, Express 4                     |
| AI Model  | Google Gemini (via `@google/genai`)    |
| Config    | dotenv (`.env` file)                   |

## Project Structure

```
SmartDiag Ai/
├── index.html            # Single-page application (landing + checker + results)
├── css/
│   └── styles.css        # Custom animations, components, and visual effects
├── js/
│   ├── app.js            # Main controller — state, navigation, API calls
│   ├── data.js           # Symptom catalog, risk levels, fallback questions
│   ├── storage.js        # localStorage wrapper for symptom history
│   └── ui.js             # UI rendering (cards, modals, toasts)
├── server.js             # Express backend + Gemini API proxy + safety layer
├── tests/                # (optional) test suite
├── .env.example          # Environment variable template
├── package.json          # Node.js dependencies
└── README.md
```

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

Copy `.env.example` to `.env` and add your Gemini API key:

```bash
cp .env.example .env
```

Then edit `.env`:

```
GEMINI_API_KEY=your-key-here
GEMINI_MODEL=gemini-3.5-flash-lite
PORT=8000
```

> Get a free API key at [Google AI Studio](https://aistudio.google.com/apikey).  
> If you leave `GEMINI_API_KEY` blank, the app runs in **demo mode** using the built-in offline engine.

### 3. Run the server

```bash
npm.cmd start
```

The app opens automatically at **http://localhost:8000**.

## How It Works

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────┐
│   Frontend   │────▶│  Express Backend  │────▶│  Gemini API  │
│  (HTML/JS)   │◀────│  (server.js)     │◀────│  (Google)    │
└──────────────┘     │                  │     └──────────────┘
                     │  Safety Layer:   │
                     │  • Pre-LLM check │
                     │  • Post-LLM val  │
                     │  • Offline fallback │
                     └──────────────────┘
```

1. **Describe** — User types symptoms or selects from the library
2. **Questions** — AI generates context-aware follow-up questions
3. **Analyze** — Gemini provides educational explanations, risk levels, and next steps
4. **Safety** — Emergency keywords are checked before and after the AI call

## Features

- **AI-Powered Analysis** — Google Gemini cross-references symptoms against medical knowledge
- **Offline Fallback** — Built-in pattern-matching engine works without an API key
- **Emergency Detection** — 9 red-flag patterns trigger urgent warnings
- **Response Validation** — All AI outputs are sanitized and clamped
- **Symptom History** — localStorage-based tracking (up to 50 entries)
- **Responsive Design** — Works on desktop, tablet, and mobile

## API Endpoints

| Method | Path             | Description                        |
|--------|------------------|------------------------------------|
| GET    | `/api/health`    | Server status and mode info        |
| POST   | `/api/questions` | Generate follow-up questions       |
| POST   | `/api/analyze`   | Full symptom analysis              |

## Deployment

The app is a standard Node.js application suitable for any hosting platform:

| Platform       | Command                    |
|----------------|----------------------------|
| **Render**     | `npm start`                |
| **Railway**    | `npm start`                |
| **Fly.io**     | `npm start`                |
| **Heroku**     | `npm start`                |

Set `GEMINI_API_KEY` as an environment variable in your hosting platform's dashboard.

## License

Hackathon Project
