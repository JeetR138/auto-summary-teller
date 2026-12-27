# Auto Summary Teller

A Streamlit web app that summarizes pasted text or uploaded documents (`PDF`, `DOCX`, `TXT`) using Hugging Face's `facebook/bart-large-cnn` model.

## Features

- **Paste or upload:** Accepts direct text input as well as `.pdf`, `.docx`, and `.txt` files (`pdfplumber` and `python-docx`).
- **Chunked summarization:** Splits long documents into 4,096-character chunks and combines chunk summaries into a final summary.
- **Adjustable length:** Sidebar slider to control approximate target summary length (1–10 sentences).
- **Chunk preview:** Optional toggle to inspect per-chunk summaries as they complete.
- **Export:** Download the final summary directly as `summary.txt`.

## Project Structure

```text
auto-summary-teller/
├── app.py             # Streamlit UI and summarization workflow
├── utils.py           # Model loader, file extractors, and text chunker
├── requirements.txt   # Python dependencies
├── packages.txt       # System packages for deployment
└── runtime.txt        # Python runtime specification
```

## Run Locally

```bash
git clone https://github.com/JeetR138/auto-summary-teller.git
cd auto-summary-teller
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

The first run downloads the `facebook/bart-large-cnn` weights from Hugging Face and caches the pipeline in memory with `lru_cache`.
