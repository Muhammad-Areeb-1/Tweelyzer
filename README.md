# Tweelyzer

AI-powered analysis for Twitter/X posts. Paste a tweet URL and Tweelyzer will:

- **Analyze sentiment**: positive, neutral or negative, with scores
- **Detect claims**: decide whether the tweet makes a check-worthy factual claim
- **Fact-check**: search the web for evidence, compare each piece against the claim with a natural language inference (NLI) model, and return a verdict (`Likely True`, `Possibly True`, `Possibly False`, `Likely False` or `Unclear`) with the evidence behind it

## Demo

<p align="center">
  <a href="https://github.com/user-attachments/assets/7ab2ef52-3074-42ff-b6e5-c0adae3f1ec4">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/media/demo-dark.jpg">
      <img alt="Tweelyzer demo: a viral tweet is analyzed, fact-checked as Likely False with 91% confidence, and exported as a report" src="docs/media/demo-light.jpg" width="800">
    </picture>
  </a>
</p>

https://github.com/user-attachments/assets/7ab2ef52-3074-42ff-b6e5-c0adae3f1ec4

## How it works

```mermaid
flowchart LR
    U[User] -->|tweet URL| FE[React frontend]
    FE -->|POST /analyze-tweet| BE[FastAPI backend]
    BE --> T[Fetch tweet<br/>RapidAPI]
    T --> S[Sentiment<br/>VADER]
    T --> C[Claim detection<br/>XLM-RoBERTa]
    C -->|is a claim| Q[Query extraction<br/>spaCy + TextRank]
    Q --> G[Web search<br/>Google Programmable Search]
    G --> E[Evidence extraction<br/>trafilatura]
    E --> N[Verification<br/>RoBERTa-large NLI]
    N --> V[Verdict]
    S --> R[JSON response]
    V --> R
    R --> FE
```

## Repository structure

| Folder | Description |
|---|---|
| [`backend/`](backend) | FastAPI service running the analysis pipeline ([README](backend/README.md)) |
| [`frontend/`](frontend) | React + TypeScript web app ([README](frontend/README.md)) |

## Quick start

You need Python 3.10+, Node.js 18+, and API keys for [Google Programmable Search](https://programmablesearchengine.google.com) and a RapidAPI Twitter data endpoint.

**1. Backend** (http://127.0.0.1:8000)

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # then fill in your API keys
uvicorn main:app --reload
```

**2. Frontend** (http://localhost:8080), in a second terminal

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

Open http://localhost:8080 and paste a tweet URL. The first analysis takes longer while the Hugging Face models download.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI, httpx |
| NLP / ML | Hugging Face Transformers, PyTorch, spaCy, PyTextRank, VADER |
| Data sources | RapidAPI (tweets), Google Programmable Search (evidence) |

## Models

| Task | Model |
|---|---|
| Claim detection | [`SophieTr/xlm-roberta-base-claim-detection-clef21-24`](https://huggingface.co/SophieTr/xlm-roberta-base-claim-detection-clef21-24) |
| Natural language inference | [`ynie/roberta-large-snli_mnli_fever_anli_R1_R2_R3-nli`](https://huggingface.co/ynie/roberta-large-snli_mnli_fever_anli_R1_R2_R3-nli) |
