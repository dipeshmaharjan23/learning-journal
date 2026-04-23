# Learning Journal — Data Science & AI/LLM Engineering

A public record of my 9-month journey transitioning from frontend development (React/TypeScript) into Data Science or AI/LLM Engineering.

**Started:** April 23, 2026
**Target completion:** January 2027
**Commitment:** 3–4 hours/day, 6 days/week (~21 hrs/week)

---

## Why this repo exists

I'm a frontend developer working on a healthcare information management system (HMIS). I've shipped real production software for years, but I want to switch tracks into AI/ML engineering or data science.

This repo is my public commitment. Every project, exercise, and experiment I complete during the 9-month roadmap lives here. It serves three purposes:

1. **Accountability** — public progress is harder to abandon than private notes.
2. **Portfolio foundation** — by the end, this repo should demonstrate real capability, not tutorial completion.
3. **Reference** — my own future-me will thank present-me for documenting what I learned and when.

---

## About me

I'm Dipesh, a frontend engineer from Nepal. My day job is building healthcare software with React, TypeScript, Ant Design, Redux, and TanStack Query. I've worked on features like WebSocket-based voice transcription, biometric integration, and various clinical workflow tools. That domain experience is something I plan to leverage here — healthcare AI is a specialization I'm genuinely interested in.

My target: become hireable as a Data Scientist or AI/LLM Engineer within 9–12 months.

---

## The roadmap

The full roadmap is broken into four phases across 9 months. Each phase ends with a flagship project that demonstrates the skills from that phase.

### Phase 1: Foundations (Months 1–2)

**Goal:** Fluent in the core tooling of data work.

- **Month 1:** Python (pandas, numpy), SQL, Git workflow, data visualization
- **Month 2:** Descriptive + inferential statistics, linear algebra intuition, first ML with scikit-learn

### Phase 2: Classical ML + First LLM Work (Months 3–4)

**Goal:** Deep in classical ML; comfortable with LLM APIs.

- **Month 3:** Tree-based models, unsupervised learning, feature engineering, model evaluation, sklearn pipelines
- **Month 4:** LLM API fundamentals, prompt engineering, neural network basics, PyTorch, transfer learning

**Flagship Project 1:** End-to-end ML project with deployment (Week 12)

### Phase 3: AI Systems (Months 5–6)

**Goal:** Build production-grade AI features.

- **Month 5:** Embeddings, vector databases, RAG systems, evaluation (RAGAS), observability (Langfuse)
- **Month 6:** Agents, tool use, multi-agent systems, fine-tuning basics, local inference (Ollama)

**Flagship Project 2:** Production RAG system deployed with metrics (Week 20)

**Specialization decision:** At Week 24, I commit to either Data Scientist or AI/LLM Engineer track.

### Phase 4: Specialization + Portfolio (Months 7–9)

**Goal:** Go deep in chosen track; build portfolio; interview.

- **Month 7–8:** Specialization deep dive; portfolio polish; blog posts
- **Month 9:** Interview prep, applications, mock interviews, real interviews

**Flagship Project 3:** Domain-specific (healthcare) project applying everything learned (Week 32)

---

## Repo structure

```
learning-journal/
├── README.md                  # This file
├── week-01/
│   ├── day-01/                # Daily practice code
│   ├── day-02/
│   ├── ...
│   └── mini-project/          # Saturday project
├── week-02/
│   ├── ...
├── flagships/
│   ├── flagship-01-ml/        # Week 12 project
│   ├── flagship-02-rag/       # Week 20 project
│   └── flagship-03-domain/    # Week 32 project
├── notes/
│   ├── python-gotchas.md
│   ├── statistics-cheatsheet.md
│   └── ...                    # Personal notes on concepts
└── journal/
    └── entries.md             # Reflection log
```

Each week has its own folder. Each day's work goes in a subfolder. Saturday mini-projects live in the week folder. Flagship projects get their own top-level folder.

---

## Progress tracking

| Phase | Weeks | Status | Started | Completed |
|-------|-------|--------|---------|-----------|
| Foundations | 1–8 | 🟡 In Progress | 2026-04-23 | — |
| Classical ML + LLMs | 9–16 | ⬜ Not Started | — | — |
| AI Systems | 17–24 | ⬜ Not Started | — | — |
| Specialization + Portfolio | 25–36 | ⬜ Not Started | — | — |

### Week-by-week

| Week | Focus | Status |
|------|-------|--------|
| 1 | Python fundamentals | 🟡 In Progress |
| 2 | Python for data (pandas + numpy) | ⬜ |
| 3 | SQL fundamentals | ⬜ |
| 4 | Visualization + Git + EDA Project | ⬜ |
| 5 | Descriptive stats + probability | ⬜ |
| 6 | Inferential stats + hypothesis testing | ⬜ |
| 7 | Linear algebra + calculus intuition | ⬜ |
| 8 | First ML with scikit-learn | ⬜ |

*(Updates weekly.)*

---

## Flagship projects

### 🚧 Flagship 1: End-to-End ML Project *(Week 12 — not started)*
A real ML problem taken from data collection through deployment. Planned: healthcare-related prediction (e.g., patient no-show rates or equipment failure prediction) deployed with Streamlit or Gradio.

### 🚧 Flagship 2: Production RAG System *(Week 20 — not started)*
Retrieval-Augmented Generation system over a real document corpus (likely clinical guidelines or medical research). With proper evaluation (RAGAS), cost tracking, and observability (Langfuse).

### 🚧 Flagship 3: Domain Application *(Week 32 — not started)*
A healthcare-focused AI/DS project leveraging HMIS domain experience. Specific scope TBD based on specialization chosen at Week 24.

---

## Weekly projects

A small applied project every Saturday. The goal is fluency through repetition, not perfection.

- Week 1: CSV reader script (standard library only) — *in progress*
- Week 2: Data cleaning pipeline for messy dataset
- Week 3: SQL problem set (15 business questions)
- Week 4: EDA project on real dataset
- *(…continues through Week 36)*

---

## Tech stack I'll learn

### Languages & core
- Python (primary)
- SQL (Postgres, sqlite)
- Bash (basic)

### Data & ML
- pandas, numpy
- scikit-learn
- PyTorch
- XGBoost, LightGBM
- matplotlib, seaborn, plotly
- Hugging Face transformers

### AI/LLM stack
- Anthropic Python SDK
- OpenAI Python SDK
- LangChain / LangGraph
- Vector databases: Chroma, Qdrant, pgvector
- RAGAS (evaluation)
- Langfuse (observability)
- Ollama (local inference)

### Infrastructure
- Docker (basic)
- FastAPI (for LLM serving)
- PostgreSQL + pgvector
- Redis (caching)
- Railway / Render / Hugging Face Spaces (deployment)

---

## Resources I'm using

Kept intentionally minimal. No tutorial hoarding.

### Books
- **Hands-On Machine Learning** by Aurélien Géron
- **AI Engineering** by Chip Huyen (2025)
- **Python for Data Analysis** by Wes McKinney
- **Practical Statistics for Data Scientists** by Bruce & Bruce

### Courses
- fast.ai Practical Deep Learning
- Karpathy's Zero to Hero (YouTube)
- Andrew Ng ML Specialization (Coursera)
- DeepLearning.AI short courses (various)

### Practice
- Kaggle (ML datasets and competitions)
- StrataScratch (SQL and ML interview problems)
- LeetCode (SQL and light algorithm practice)

### YouTube (for intuition)
- 3Blue1Brown (math)
- StatQuest (stats)

---

## Rules I've set for myself

1. **One rest day per week, minimum.** Sundays. Non-negotiable. Burnout kills projects.
2. **Ship before polish.** Deployed B-grade > perfect on my hard drive.
3. **Commit daily, even small things.** The habit matters more than the line count.
4. **Write in my own words.** No copy-pasting from tutorials into the journal.
5. **Finish one book before starting another.** Resist the siren song of the next shiny resource.
6. **When stuck for 30+ min, ask for help or pivot.** Stubbornness is not productivity.
7. **Document failures too.** What didn't work and why belongs here as much as what did.

---

## What "success" looks like

By end of 9 months, I want to have:

- ✅ 3 polished flagship projects deployed and documented
- ✅ ~30 smaller weekly projects demonstrating fluency
- ✅ Strong Python, SQL, pandas, scikit-learn
- ✅ Working knowledge of deep learning and PyTorch
- ✅ Production-grade LLM engineering skills (RAG, agents, evaluation)
- ✅ 5+ technical blog posts explaining my work
- ✅ A LinkedIn profile that reflects this journey
- ✅ Interview-ready for Data Scientist or AI/LLM Engineer roles

If I hit all of that and get interviews but no offers, I still consider the journey a win. The skills are durable; opportunities will come.

---

## Connect

- **GitHub:** [this profile]
- **LinkedIn:** [your URL]
- **Email:** [your email]

Feedback, suggestions, and "I went through something similar" stories are welcome via GitHub issues.

---

## Updates

I'll update this README every Sunday during my weekly review. Big milestones also get their own journal entry in `journal/entries.md`.

Current status: **Week 1, Day 1 — just getting started.**

Thanks for reading. Back to the code.