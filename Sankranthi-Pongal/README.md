# Sankranthi / Pongal 2027 Research Project

## Setup

1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Install dependencies:
   `python -m pip install -r requirements.txt`
4. Create a local `.env` file in this folder containing:
   `GOOGLE_API_KEY=your_new_api_key_here`
5. Keep `.env` private. Never commit or share it.
6. Fetch the official source pages:
   `python fetch_sources.py`
7. Generate and validate the report:
   `python simple_tut.py`

## Reliability and safety notes

- The API key is loaded from `.env` and is never printed.
- Gemini calls use one application-controlled retry loop with capped exponential backoff and jitter.
- Only temporary rate-limit, server, and network failures are retried.
- JSON validation checks the five required states, nested objects, arrays, fact and forecast fields, sentiment labels, and confidence-score types.
- HTTP success means a page was retrieved; it does not independently verify the claims in that page.
- No `.env`, API key, or Git history is included in this ZIP.
