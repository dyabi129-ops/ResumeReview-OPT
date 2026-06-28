# ResumeReview-OPT

> **A Constrained Multi-Agent Optimization Framework for ATS-Aware Resume Alignment**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32%2B-FF4B4B?logo=streamlit)](https://streamlit.io/)
[![Groq](https://img.shields.io/badge/LLM-LLaMA%203.3%2070B%20via%20Groq-orange)](https://groq.com/)
[![SBERT](https://img.shields.io/badge/Embeddings-SBERT%20MiniLM--L6--v2-green)](https://www.sbert.net/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

---

## Overview

**ResumeReview-OPT** is a constrained multi-agent system designed to iteratively align a candidate's resume with a target job description (JD) while strictly preserving factual accuracy. The framework combines large language model (LLM) reasoning via Groq's LLaMA 3.3 70B, semantic similarity scoring via Sentence-BERT (SBERT), and rule-based ATS (Applicant Tracking System) simulation into a closed-loop optimization pipeline.

The system addresses a critical limitation of naive AI resume tools: **hallucination of credentials**. Every optimization pass is governed by hard constraints that prevent the model from fabricating experience, skills, or qualifications not present in the original document.

### Key Contributions

- A **five-agent pipeline** covering parsing, ATS simulation, semantic matching, constrained optimization, and interview prediction.
- A **constraint feedback loop** that iteratively re-scores and re-optimizes the resume over multiple passes.
- A **zero-cost deployment** model — the entire system runs on free-tier APIs (Groq) and locally-executed models (SBERT).
- A **production-grade Streamlit UI** with PDF upload/export, keyword diff highlighting, and interview question generation.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Streamlit Frontend                        │
│              (app.py — PDF upload, results dashboard)            │
└────────────────────────────┬────────────────────────────────────┘
                             │
             ┌───────────────▼───────────────┐
             │         Parsing Agent          │  ← LLaMA 3.3 70B (Groq)
             │  resume + JD → structured JSON │
             └───────────────┬───────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                                         │
┌───────▼────────┐                    ┌──────────▼──────────┐
│  ATS Simulation│                    │  Semantic Matching   │
│     Agent      │                    │       Agent          │
│ (rule-based,   │                    │  (SBERT, local CPU)  │
│  no API cost)  │                    └──────────┬──────────┘
└───────┬────────┘                               │
        │                                        │
        └──────────────┬─────────────────────────┘
                       │
             ┌─────────▼─────────┐
             │  Optimization      │  ← LLaMA 3.3 70B (Groq)
             │      Agent        │     Constrained rewrite
             └─────────┬─────────┘
                       │
             ┌─────────▼─────────┐
             │  Feedback Loop    │  ← Iterates steps above
             │  (1–3 iterations) │     until score improves
             └─────────┬─────────┘
                       │
             ┌─────────▼─────────┐
             │  Interview Agent  │  ← LLaMA 3.3 70B (Groq)
             │  Question Gen     │     Technical / Behavioral
             └───────────────────┘
```

---

## Agent Descriptions

| Agent | File | Role | Method |
|---|---|---|---|
| **Parsing Agent** | `agents/parsing_agent.py` | Extracts structured fields from resume and JD | LLaMA 3.3 70B via Groq API |
| **ATS Simulation Agent** | `agents/ats_simulation_agent.py` | Scores keyword coverage and section structure | Rule-based (no API) |
| **Semantic Matching Agent** | `agents/semantic_matching_agent.py` | Measures embedding-level alignment | SBERT `all-MiniLM-L6-v2` |
| **Optimization Agent** | `agents/optimization_agent.py` | Rewrites resume under factual constraints | LLaMA 3.3 70B via Groq API |
| **Interview Agent** | `agents/interview_agent.py` | Predicts likely interview questions | LLaMA 3.3 70B via Groq API |

---

## Project Structure

```
ResumeReview-OPT/
│
├── app.py                        # Main Streamlit application
├── requirements.txt              # Python dependencies
├── .env.example                  # Environment variable template
├── .gitignore                    # Git exclusions (API keys, venv, etc.)
├── LICENSE                       # MIT License
├── README.md                     # This file
│
├── agents/
│   ├── __init__.py
│   ├── parsing_agent.py          # LLM-based resume + JD parser
│   ├── ats_simulation_agent.py   # Rule-based ATS scorer
│   ├── semantic_matching_agent.py# SBERT cosine similarity scorer
│   ├── optimization_agent.py     # Constrained LLM resume optimizer
│   └── interview_agent.py        # Interview question generator
│
├── utils/
│   ├── __init__.py
│   ├── pdf_reader.py             # PyMuPDF-based PDF text extractor
│   ├── pdf_exporter.py           # FPDF2-based resume PDF exporter
│   └── feedback_loop.py          # Iterative optimization orchestrator
│
└── docs/
    └── pipeline_overview.md      # Extended technical documentation
```

---

## Installation

### Prerequisites

- Python 3.9 or higher
- A free [Groq API key](https://console.groq.com) (no credit card required)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/ResumeReview-OPT.git
cd ResumeReview-OPT
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv

# Activate on Linux/macOS:
source venv/bin/activate

# Activate on Windows:
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** The first run will download the SBERT model (`all-MiniLM-L6-v2`, ~90 MB). This is cached locally after the first download.

### 4. Configure your API key

```bash
cp .env.example .env
# Edit .env and add your Groq API key
```

Or set it directly as an environment variable:

```bash
export GROQ_API_KEY=gsk_your_key_here   # Linux/macOS
set GROQ_API_KEY=gsk_your_key_here      # Windows CMD
```

### 5. Run the application

```bash
streamlit run app.py
```

Open your browser at **http://localhost:8501**

---

## Usage

1. **Upload or paste your resume** — PDF upload or plain text input supported.
2. **Paste the job description** — from any job posting.
3. **Click "Run Optimization Pipeline"** — the system runs the full 5-agent pipeline.
4. **Review results:**
   - ATS score (keyword coverage + structure)
   - Semantic similarity score (SBERT cosine)
   - Optimized resume with diff highlighting
   - Missing vs. matched keywords
5. **Download your optimized resume** as a formatted PDF.
6. **Generate interview questions** tailored to the role and your background.

---

## Pipeline Details

### Scoring Formula

The ATS score is computed as a weighted combination:

```
ATS Score = 0.70 × Keyword Score + 0.30 × Structure Score
```

**Keyword Score** = `matched_keywords / total_target_keywords × 100`

**Structure Score** = presence of standard resume sections (Skills, Experience, Education, Summary, Certifications) × 20 points each.

**Semantic Similarity** = cosine similarity between SBERT embeddings of the full resume text and full JD text.

### Constraint System

The Optimization Agent is prompted with hard constraints on every call:
- No fabrication of companies, job titles, dates, or degrees
- No addition of sections absent from the original resume
- Missing keywords are integrated only where contextually genuine
- Output must remain professional and human-readable

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `streamlit` | ≥1.32.0 | Web UI framework |
| `groq` | ≥0.9.0 | Groq API client (LLaMA 3.3 70B) |
| `sentence-transformers` | ≥2.7.0 | SBERT semantic embeddings |
| `torch` | ≥2.0.0 | PyTorch backend for SBERT |
| `pymupdf` | ≥1.24.0 | PDF text extraction (PyMuPDF / fitz) |
| `fpdf2` | ≥2.7.0 | PDF generation for resume export |

---

## Security Note

**Never commit your Groq API key to Git.** The `.gitignore` in this repository excludes `.env` files. Always use environment variables or a secrets manager in production.

If you accidentally commit a key, rotate it immediately at [console.groq.com](https://console.groq.com).

---

## Academic Context

This project was developed as part of a research initiative at **Vistula University (Akademia Finansów i Biznesu Vistula), Warsaw** exploring practical multi-agent AI systems for career assistance. A companion IEEE-format conference paper describes the system design, evaluation methodology, and experimental results in detail.

**Authors:** Haytham (lead), Erlanbek Arapbaev, Paul Odimmegwa, Takura Lionel Muparutsa, Kumar Nalinaksh

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for full terms.

---

## Acknowledgements

- [Groq](https://groq.com/) for free, high-speed LLaMA inference
- [Sentence-Transformers](https://www.sbert.net/) (Reimers & Gurevych, 2019) for SBERT
- [Streamlit](https://streamlit.io/) for the rapid UI framework
- [Meta AI](https://ai.meta.com/) for LLaMA 3
