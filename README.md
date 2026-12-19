# Customer Feedback Analyzer

A small two-process demo: a FastAPI service uses Google's Gemini API to classify one customer review, while a Streamlit dashboard batches reviews, summarizes results, and stores them in a local SQLite database.

## Problem

Small teams may need a quick way to group customer comments by sentiment and topic. This project demonstrates a simple analysis API and dashboard; it is not a validated sentiment-analysis product.

## Features

- `POST /analyze` returns a sentiment label, a 1–5 score, and a one-word theme.
- Streamlit accepts one review per line and calls the local API for each review.
- The dashboard displays results, average score, positive-review percentage, and the most common theme.
- SQLite can save the current result batch and show saved history.
- Includes `sample_reviews.txt` for local experimentation.

## Architecture

```mermaid
flowchart LR
    U[Reviews entered in Streamlit] --> A[FastAPI POST /analyze]
    A --> G[Gemini structured response]
    G --> R[Analysis: label, score, theme]
    R --> S[Streamlit results and summary]
    S --> DB[(SQLite feedback.db)]
    DB --> H[Saved history]
```

## Workflow

1. Start the FastAPI development server.
2. Start the Streamlit dashboard in a second terminal.
3. Paste reviews, one per line, and select **Analyze**.
4. The dashboard posts each review to the local API, displays successful responses and error rows, and calculates summary values.
5. Select **Save to database** to insert the current batch in SQLite.

## Project structure

```text
.
├── api.py              # FastAPI endpoint and Gemini call
├── app.py              # Streamlit dashboard and API client
├── database.py         # SQLite initialization and queries
├── sample_reviews.txt  # Example input
├── pyproject.toml      # uv project metadata and dependencies
└── README.md
```

## Setup

Requires Python 3.12 or newer and [`uv`](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/omkars0044/feedback_analyzer.git
cd feedback_analyzer
uv sync
```

Set `GOOGLE_API_KEY` in your local environment or an untracked `.env` file:

```dotenv
GOOGLE_API_KEY=replace-with-your-own-key
```

Run the services in separate terminals:

```bash
uv run fastapi dev api.py
```

```bash
uv run streamlit run app.py
```

The API documentation is available at `http://127.0.0.1:8000/docs` while the backend is running. The Streamlit frontend posts to `http://127.0.0.1:8000/analyze`.

## API

`POST /analyze`

Request:

```json
{"text": "The delivery was late, but the food was good."}
```

Response shape:

```json
{"label": "positive", "score": 4, "theme": "delivery"}
```

The values above illustrate the schema only; Gemini output can vary. `label` is prompted to be `positive`, `negative`, or `neutral`; `score` is intended to be 1–5; and `theme` is intended to be one lowercase word.

## Data and error handling

- `database.py` creates `feedback.db` in the current working directory. The table stores review text, label, score, and theme; it has no retention or deletion policy.
- The frontend catches request/response-processing exceptions and appends an error row, but it does not set a request timeout or display the exception details.
- The API does not define explicit validation for model results beyond Gemini's response schema and has no custom error response handling.
- Each review is sent to Google Gemini. Use synthetic or approved data and do not commit database files or API keys.

## Testing and evaluation

No automated test suite is included. Use `sample_reviews.txt`, verify the `/docs` endpoint, test a batch with blank lines, and check SQLite save/load behavior. Validate classifications against human-reviewed examples; the current project does not measure model quality or latency.

## Limitations and future work

- SQLite is local to one process/filesystem; there is no authentication or multi-user access control.
- The frontend calls the API once per review, without timeout, retry policy, or concurrency.
- Add unit tests, request timeouts, explicit API error handling, review-data retention controls, and a small labeled evaluation set.

## Course context and license

The original documentation described this as a course project and referenced lessons, but no course/provider or separate author attribution was recorded in the repository. No attribution has been removed; add the original course details if available. No license file is present, so all rights are reserved unless the repository owner adds a license.
