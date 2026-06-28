# Pipeline Overview — Technical Documentation

## 1. Parsing Agent

**File:** `agents/parsing_agent.py`  
**Model:** LLaMA 3.3 70B via Groq API  
**Temperature:** 0 (deterministic)

The Parsing Agent makes two separate API calls per session:

1. **Resume parsing** — extracts `skills`, `experience` (with per-role bullets), `education`, `certifications`, and `summary` into a JSON object.
2. **JD parsing** — extracts `required_skills`, `preferred_skills`, `responsibilities`, `required_experience_years`, `education_requirement`, and `keywords`.

Both prompts instruct the model to return **only raw JSON** with no markdown fences or commentary. A `clean_json()` helper strips any stray backtick fences the model occasionally emits despite the instruction.

---

## 2. ATS Simulation Agent

**File:** `agents/ats_simulation_agent.py`  
**Method:** Pure rule-based (no API call)

Scoring is split into two components:

### Keyword Score (70% weight)
- Combines `keywords` and `required_skills` from the parsed JD into a deduplicated target list.
- Checks each keyword against the resume's parsed `skills` field and all experience bullet points (case-insensitive substring match).
- `keyword_score = matched / total × 100`

### Structure Score (30% weight)
- Awards 20 points each for the presence of: Skills, Experience, Education, Summary, Certifications sections.
- `structure_score = section_hits / 5 × 100`

### Overall ATS Score
```
overall = 0.70 × keyword_score + 0.30 × structure_score
```

---

## 3. Semantic Matching Agent

**File:** `agents/semantic_matching_agent.py`  
**Model:** `all-MiniLM-L6-v2` (runs locally, ~90 MB)

Encodes the full resume text and full JD text as dense vectors, then computes cosine similarity using `sentence_transformers.util.cos_sim`.

| Similarity Range | Label |
|---|---|
| ≥ 0.75 | High ✅ |
| 0.50 – 0.74 | Medium ⚠️ |
| < 0.50 | Low ❌ |

---

## 4. Optimization Agent

**File:** `agents/optimization_agent.py`  
**Model:** LLaMA 3.3 70B via Groq API  
**Temperature:** 0.4 (slight creativity, not hallucination-prone)

The prompt enforces six hard constraints:

1. No fabrication of experience, skills, or achievements.
2. Only rephrasing, reordering, or reframing of existing content.
3. Integration of missing keywords only where contextually genuine.
4. Preservation of all factual information (names, dates, titles).
5. Professional, human-readable output.
6. No new sections beyond those in the original.

---

## 5. Constraint Feedback Loop

**File:** `utils/feedback_loop.py`

Each iteration of the loop:

1. Reads `missing_keywords` from the previous ATS result.
2. Calls the Optimization Agent to rewrite the resume.
3. Performs a lightweight skill re-extraction (`_extract_skills_simple`) from the optimized text (no API call).
4. Re-scores with the ATS Agent and Semantic Agent.
5. Returns the new scores and optimized text.

The loop runs 1–3 times (configurable in the UI). Scores are tracked across iterations and displayed as a progression chart in the app.

---

## 6. Interview Agent

**File:** `agents/interview_agent.py`  
**Model:** LLaMA 3.3 70B via Groq API  
**Temperature:** 0.5

Generates four categories of interview questions:
- **Technical** (4 questions) — role-specific skills and tools.
- **Behavioral** (4 questions) — "Tell me about a time..." STAR-format prompts.
- **Situational** (3 questions) — "What would you do if..." scenarios.
- **Industry-specific** (3 questions) — tailored to the declared industry sector.

---

## Design Decisions

### Why Groq + LLaMA?
Both are free-tier accessible, enabling zero-cost academic reproducibility. Groq's inference speed (~500 tok/s) keeps the full pipeline under 15 seconds end-to-end.

### Why SBERT locally instead of an embedding API?
`all-MiniLM-L6-v2` provides strong sentence-level similarity at ~90 MB with no API cost or latency. It runs on CPU within 1–2 seconds.

### Why rule-based ATS simulation?
Real ATS systems are proprietary and opaque. A transparent rule-based scorer allows the system to explain exactly which keywords are matched or missing — something a black-box API cannot provide.

### Why iterative feedback?
A single optimization pass often improves the ATS keyword score but may reduce semantic coherence. The iterative loop allows the system to self-correct across passes, balancing both metrics.
