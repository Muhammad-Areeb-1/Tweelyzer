# Tweelyzer Backend

FastAPI service that takes a tweet URL and returns the tweet's data, its sentiment, whether it makes a factual claim, and (if it does) a fact-check verdict backed by web evidence.

## Pipeline

1. **Fetch tweet**: tweet text, author and engagement metrics via RapidAPI (`utils/tweet_extractor.py`)
2. **Sentiment**: VADER sentiment scores (`analyzers/sentiment_analyzer.py`)
3. **Claim detection**: XLM-RoBERTa classifier fine-tuned on CLEF CheckThat! (`SophieTr/xlm-roberta-base-claim-detection-clef21-24`) (`analyzers/claim_detector.py`)
4. **Query extraction**: spaCy + PyTextRank key phrases turned into search queries (`utils/query_extractor.py`)
5. **Evidence retrieval**: Google Programmable Search, then page text extraction with trafilatura / BeautifulSoup (`search/google_search.py`, `utils/fetcher.py`)
6. **Verification**: RoBERTa-large NLI (`ynie/roberta-large-snli_mnli_fever_anli_R1_R2_R3-nli`) scores each evidence sentence against the claim (`analyzers/nli_verifier.py`)
7. **Verdict**: evidence scores aggregated into `Likely True`, `Possibly True`, `Possibly False`, `Likely False` or `Unclear` (`NOT A CLAIM` if step 3 finds no claim) (`analyzers/fact_checker.py`)

## Project structure

```
main.py              FastAPI app and /analyze-tweet endpoint
analyzers/           claim detection, NLI, sentiment, fact-check orchestration
models/              Pydantic request/response models
search/              Google Programmable Search client
utils/               tweet fetching, page fetching, query extraction, text helpers
```

## Setup

Requires Python 3.10+.

```bash
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in the keys:

| Variable | Purpose |
|---|---|
| `GOOGLE_API_KEY` | Google Custom Search JSON API key |
| `GOOGLE_CX` | Programmable Search Engine ID |
| `RAPIDAPI_KEY` | RapidAPI key for the Twitter data endpoint |
| `RAPIDAPI_HOST` | RapidAPI host for that endpoint |
| `ALLOWED_ORIGINS` | Optional. Comma-separated CORS origins (default: `http://localhost:8080,http://127.0.0.1:8080`) |

## Run

```bash
uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`, with interactive docs at `http://127.0.0.1:8000/docs`. The Hugging Face models download on first use, so the first request takes longer.

## API

### `POST /analyze-tweet`

```json
{ "url": "https://x.com/<user>/status/<tweet_id>" }
```

The response includes the tweet's `text`, `author`, engagement counts (`likes`, `retweets`, `replies`, ...), `sentiment`, `is_claim`, and `fact_check` (verdict plus supporting/refuting evidence). See `models/tweet_response.py` for the full schema.

| Status | Meaning |
|---|---|
| `400` | Invalid tweet URL |
| `500` | Upstream or pipeline error (message in `detail`) |
