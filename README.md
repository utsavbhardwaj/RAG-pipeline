# EduAI Study Assistant
### AI-Powered Exam Preparation Platform for CBSE Class 10 Social Science

> **Version:** 1.1 (Pipeline Validation Build) | **Target:** CBSE Class 10 SST — History, Geography, Civics, Economics

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [System Architecture](#2-system-architecture)
3. [Complete Pipeline Walkthrough](#3-complete-pipeline-walkthrough)
   - [Phase A: Content Ingestion & Indexing Pipeline](#phase-a-content-ingestion--indexing-pipeline)
   - [Phase B: Question Generation Pipeline](#phase-b-question-generation-pipeline)
   - [Phase C: Answer Evaluation Pipeline](#phase-c-answer-evaluation-pipeline)
   - [Phase D: Analytics Pipeline](#phase-d-analytics-pipeline)
4. [Data Flow Diagram](#4-data-flow-diagram)
5. [Tech Stack](#5-tech-stack)
6. [Project Structure](#6-project-structure)
7. [Setup & Installation](#7-setup--installation)
8. [Running the Pipeline](#8-running-the-pipeline)
9. [Pipeline Configuration](#9-pipeline-configuration)
10. [Input Data Specifications](#10-input-data-specifications)
11. [Component Reference](#11-component-reference)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Project Overview

EduAI Study Assistant is an AI-powered exam preparation system designed exclusively for CBSE Class 10 Social Science (SST). The platform solves a specific, well-defined problem: students in India practice from generic question banks that do not follow the style, language, or difficulty pattern of real CBSE board exams, and they receive no feedback on handwritten answers — the exact format used in actual board exams.

**What the system does:**

The platform operates in two distinct role contexts. The **admin/content team** owns the content pipeline: they upload NCERT chapter PDFs and import curated Past Year Question (PYQ) datasets, which the system ingests, chunks, embeds, and indexes into a vector database. This happens once, benefiting every student on the platform.

The **student** never touches content. They browse subjects and chapters, configure the kind of practice questions they need (by type, Bloom's level, and topic), and the system generates original CBSE-style questions by combining RAG-retrieved chapter context with PYQ pattern analysis. The student writes answers in their physical notebook, photographs the page, and submits it. The system OCRs the handwriting, evaluates the extracted answer against NCERT content via RAG, and returns a structured evaluation with score, missing key points, factual errors, and improvement tips — all calibrated to CBSE rubrics.

**What makes this different from a generic question bank:**
- Questions are generated fresh every session, never verbatim repeats of past questions
- Generation is grounded in actual NCERT chapter text (via RAG), not hallucinated content
- PYQ dataset provides style, difficulty, and format calibration — the system mimics board exam patterns
- Evaluation is chapter-specific and CBSE-rubric aligned, not generic AI feedback
- The system tracks per-student performance across Bloom's Taxonomy levels, surfacing exactly which thinking skills and which chapters need work

---

## 2. System Architecture

The system is built around three core components working in sequence:

### Component 1: Vector Knowledge Base (ChromaDB)
Two separate ChromaDB collections store all knowledge:
- `chapter_content` — NCERT chapter text, chunked with overlap and embedded. This is the ground truth for both question generation and answer evaluation.
- `pyq_store` — Past Year Questions embedded with rich metadata (year, subject, chapter, topic, Bloom level, marks). Used for style-matching during question generation and for identifying knowledge gaps in analytics.

Both collections are built by the admin pipeline and read-only from the student's perspective.

### Component 2: Retrieval-Augmented Generation (RAG)
When a student requests questions or submits an answer for evaluation, the system performs semantic similarity search against `chapter_content` to retrieve the most relevant passages. This retrieved context is injected into the Claude API prompt, ensuring:
1. Generated questions are factually grounded in NCERT content, not invented
2. Evaluations are scored against what the textbook actually says, not generic knowledge

### Component 3: Claude API (LLM Layer)
Claude acts as both the question paper setter and the examiner. Two distinct system prompts govern these roles:
- **Question Generator prompt** — instructs Claude to behave as a CBSE question paper setter, using retrieved chapter content as the knowledge base and PYQ examples as style reference
- **Evaluator prompt** — instructs Claude to behave as a CBSE board examiner, scoring against textbook-derived key points and returning structured JSON feedback

---

## 3. Complete Pipeline Walkthrough

### Phase A: Content Ingestion & Indexing Pipeline

This is the admin-side pipeline that populates the knowledge base. It runs before any student uses the platform.

#### A1 — Chapter Content Pipeline

```
NCERT Chapter PDF
      │
      ▼
 Text Extraction (pypdf)
      │  Reads all pages, strips formatting, extracts raw text
      ▼
 Text Chunker
      │  Splits into 400-word chunks with 80-word overlap
      │  Overlap ensures no concept is cut off at a boundary
      │  Minimum chunk size filter removes noise fragments
      ▼
 ChromaDB Ingestion
      │  Each chunk stored as a document in collection: chapter_content
      │  Metadata tagged: subject, chapter_code, chapter_name
      │  ChromaDB auto-generates embeddings using its default embedding model
      ▼
 Indexed Vector Store (persistent on disk at data/chromadb/)
```

**Why chunking with overlap matters:** A concept like "Zollverein's role in German unification" may span two paragraphs. Without overlap, a chunk boundary could split this explanation in half, causing RAG retrieval to return incomplete context. The 80-word overlap ensures continuity across chunk boundaries.

**What gets stored per chunk:**
- `document` — the raw text of the chunk
- `id` — e.g., `Ch1_chunk_0`, `Ch1_chunk_1`
- `metadata.subject` — e.g., `History`
- `metadata.chapter` — e.g., `Ch1`
- `metadata.chapter_name` — e.g., `The Rise of Nationalism in Europe`

#### A2 — PYQ Dataset Pipeline

```
PYQ CSV File
      │
      ▼
 Schema Validation
      │  Required columns: question_id, year, question_text, subject,
      │  chapter, topic_name, question_type, bloom_level, marks, question_length
      │  Malformed rows flagged and dropped before indexing
      ▼
 Data Quality Check
      │  Null question_text rows removed
      │  marks < 1 rows removed
      │  Validation report printed to console
      ▼
 ChromaDB Ingestion
      │  Each PYQ stored in collection: pyq_store
      │  question_text as the embeddable document
      │  All metadata fields stored for filtered retrieval
      ▼
 Analytics View
      │  Distribution matrix printed: question_type x bloom_level
      │  Gives admin visibility before publishing to live system
      ▼
 Indexed PYQ Store (persistent on disk)
```

**Why PYQs are embedded separately from chapter content:** During question generation, the system needs to retrieve similar PYQs filtered by `question_type` (e.g., only MCQs) to use as style examples. Mixing PYQs into the chapter collection would contaminate RAG context with exam questions rather than textbook explanations.

---

### Phase B: Question Generation Pipeline

This is the student-facing pipeline triggered when a student configures and requests practice questions.

```
Student Input
  - Subject (History / Geography / Civics / Economics)
  - Chapter (Ch1-Ch8)
  - Sub-topic (optional, for targeted practice)
  - Question Type (MCQ / Short Answer / Long Answer / Conceptual)
  - Bloom's Level (Remember / Understand / Apply / Analyze / Evaluate / Create)
  - Number of Questions (1-20)
      │
      ▼
 RAG Query 1 — Chapter Context Retrieval
      │  Query: "{Subject} {Sub-topic or Chapter}"
      │  Searches: chapter_content collection
      │  Returns: top 3 most semantically similar chunks
      │  Output: ~1200 words of relevant NCERT passage text
      ▼
 RAG Query 2 — PYQ Style Retrieval
      │  Query: "{Sub-topic} {Question Type}"
      │  Searches: pyq_store collection
      │  Filter: metadata.question_type = selected type (where applicable)
      │  Returns: top 3 PYQs with Bloom level and marks in result
      │  Output: style examples showing CBSE phrasing patterns
      ▼
 Prompt Assembly
      │  System prompt: CBSE question paper setter persona + rules
      │  User prompt: student config + chapter context + PYQ examples
      │  Rules enforced in prompt:
      │    - Do NOT copy PYQs verbatim
      │    - Match CBSE board exam vocabulary and style
      │    - MCQs must have 4 options with correct answer marked
      │    - Short Answer (3M): expect ~80 words / 3-4 key points
      │    - Long Answer (5M): expect ~150 words / 5-6 key points
      │    - Honour the requested Bloom's level
      ▼
 Claude API Call
      │  Model: claude-opus-4-5
      │  Max tokens: 1500
      │  Latency target: < 5 seconds for batch of 5
      ▼
 Generated Questions (displayed in exam-paper format)
```

**The RAG + PYQ combination is key:** RAG alone would generate factually correct but generic-sounding questions. PYQ examples alone would risk verbatim repetition or overfitting to past patterns. The combination ensures questions are NCERT-grounded AND exam-pattern-calibrated — novel questions that feel like authentic board exam questions.

---

### Phase C: Answer Evaluation Pipeline

Triggered when a student photographs their handwritten answer and submits it.

```
Student Handwritten Answer (photo: JPEG / PNG)
      │
      ▼
 OCR — Tesseract Engine
      │  Converts image pixels to text
      │  Language: English (eng)
      │  Output: raw extracted text string
      │  Student sees this text for confirmation before evaluation
      ▼
 OCR Text Cleaning (implicit)
      │  Whitespace normalisation
      │  Word count reported to console
      ▼
 RAG Query — Textbook Ground Truth Retrieval
      │  Query: topic keywords from the question being evaluated
      │  Searches: chapter_content collection
      │  Returns: top 3 chunks of NCERT content relevant to the question
      │  This becomes the "ideal answer" reference for scoring
      ▼
 Prompt Assembly
      │  System prompt: CBSE board examiner persona + strict JSON output format
      │  User prompt: original question + student's OCR text + retrieved NCERT context
      │  Required JSON schema:
      │    score, marks, key_points_present[], missing_points[],
      │    factual_errors[], grammar_issues[], improvement_tips, cbse_feedback
      ▼
 Claude API Call
      │  Model: claude-opus-4-5
      │  Max tokens: 800
      │  Latency target: < 8 seconds per submission
      ▼
 JSON Response Parsing
      │  Strips markdown fences if present (```json)
      │  json.loads() parses structured result
      │  Graceful fallback if JSON malformed (prints raw response)
      ▼
 Evaluation Report
      - Score: X / Y marks (percentage + grade label)
      - Key points present (what the student got right)
      - Missing points (what needed to be included)
      - Factual errors (incorrect claims flagged)
      - Grammar issues (language quality notes)
      - Improvement tips (2-3 sentences of actionable advice)
      - CBSE feedback (one-line examiner-style summary)
```

**Why RAG-based evaluation matters:** Without RAG, Claude evaluates against its general knowledge of NCERT content — which can drift, hallucinate specific details, or miss chapter-specific emphasis. By retrieving the actual chapter chunks and including them in the evaluation prompt, the scorer is anchored to exactly what is in the textbook. Students get feedback calibrated to what their specific chapter says, not what Claude generally knows about the topic.

---

### Phase D: Analytics Pipeline

Runs after each evaluation session, aggregating performance data to surface revision priorities.

```
Session History (list of dicts: subject, chapter, bloom, score, max)
      │
      ▼
 Pandas DataFrame Construction
      │  score / max -> percentage column
      ▼
 Chapter Performance Heatmap
      │  GroupBy: subject x chapter -> mean score %
      │  Visualisation: imshow heatmap, RdYlGn colormap (red=weak, green=strong)
      │  Lets student see at a glance which chapter-subject combos need work
      ▼
 Bloom's Level Accuracy Chart
      │  GroupBy: bloom_level -> mean score %
      │  Fixed order: Remember -> Understand -> Apply -> Analyze -> Evaluate -> Create
      │  70% threshold line marked — bars below are red, above are green
      │  Shows which thinking skills (not just topics) are weak
      ▼
 Weak Chapter Rankings
      │  Sorted ascending by score % (weakest first)
      │  Colour-coded: red < 60%, amber 60-79%, green >= 80%
      │  60% threshold line marked for quick visual pass/fail read
      ▼
 Console Summary
      - Weakest chapter (name + score %)
      - Weakest Bloom level (name + score %)
      - Recommended focus area printed
      ▼
 Dashboard PNG saved to data/answers/analytics_dashboard.png
```

---

## 4. Data Flow Diagram

```
+------------------------------------------------------------------+
|                         ADMIN PIPELINE                           |
|                                                                  |
|  NCERT PDF --> Chunk --> Embed --> ChromaDB [chapter_content]    |
|  PYQ CSV  --> Validate --> Embed --> ChromaDB [pyq_store]        |
+------------------------------+-----------------------------------+
                               |  (pre-loaded, read-only for students)
                               v
+------------------------------------------------------------------+
|                        STUDENT PIPELINE                          |
|                                                                  |
|  Student Config                                                  |
|  (Subject/Chapter/Type/Bloom)                                    |
|         |                                                        |
|         +---> RAG [chapter_content] ---+                        |
|         |                              +--> Claude API          |
|         +---> RAG [pyq_store] ---------+        |               |
|                                                 v               |
|                                       Generated Questions        |
|                                                 |               |
|  Answer Photo --> OCR --> Extracted Text        |               |
|                                |                |               |
|                                +--> RAG [chapter_content]       |
|                                |                |               |
|                                +--> Claude API                  |
|                                         |                       |
|                                Evaluation Report                 |
|                                         |                       |
|                                Analytics Dashboard               |
+------------------------------------------------------------------+
```

---

## 5. Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| LLM | Anthropic Claude API (`claude-opus-4-5`) | Question generation + answer evaluation |
| Vector DB | ChromaDB (persistent, local) | Semantic search over chapter content + PYQs |
| Embeddings | ChromaDB default (all-MiniLM-L6-v2) | Automatic embedding of all documents |
| OCR | Tesseract (via pytesseract) | Handwritten answer image to text |
| PDF Parsing | pypdf | Extracting text from NCERT chapter PDFs |
| Data Processing | pandas | PYQ CSV ingestion, validation, analytics aggregation |
| Visualisation | matplotlib | Analytics dashboard charts |
| Notebook Runtime | Jupyter | Pipeline orchestration and test execution |

---

## 6. Project Structure

```
eduai_local_test/
|
+-- EduAI_Pipeline_Test.ipynb      <- Main pipeline notebook (run this)
+-- README.md                      <- This file
|
+-- data/                          <- All data lives here (auto-created)
    |
    +-- chapters/                  <- NCERT chapter source files
    |   +-- history_ch1_sample.txt <- Seed content for pipeline validation
    |
    +-- pyq/                       <- Past Year Question datasets
    |   +-- history_ch1_pyq.csv    <- Seed PYQ data for pipeline validation
    |
    +-- answers/                   <- Student answer submissions
    |   +-- my_answer.png          <- Answer image for OCR testing
    |   +-- analytics_dashboard.png <- Generated analytics output
    |
    +-- chromadb/                  <- Persistent vector database (auto-created)
        +-- chapter_content/       <- NCERT text embeddings
        +-- pyq_store/             <- PYQ embeddings with metadata
```

---

## 7. Setup & Installation

### Step 1 — Python Dependencies

```bash
pip install chromadb anthropic pandas pytesseract Pillow pypdf \
            sentence-transformers matplotlib jupyter
```

### Step 2 — Tesseract OCR Engine

The OCR pipeline requires the Tesseract binary to be installed separately from the Python package.

```bash
# macOS
brew install tesseract

# Ubuntu / Debian
sudo apt install tesseract-ocr

# Windows
# Download installer from: https://github.com/UB-Mannheim/tesseract/wiki
# Add the install path to your system PATH
```

### Step 3 — Anthropic API Key

```bash
# macOS / Linux
export ANTHROPIC_API_KEY="sk-ant-..."

# Windows (Command Prompt)
set ANTHROPIC_API_KEY=sk-ant-...

# Or set it directly in Cell 0 of the notebook:
ANTHROPIC_API_KEY = "sk-ant-..."
```

### Step 4 — Launch Notebook

```bash
cd eduai_local_test/
jupyter notebook EduAI_Pipeline_Test.ipynb
```

---

## 8. Running the Pipeline

Open the notebook and run cells **top to bottom** in order. Each cell corresponds to one pipeline stage. Use **Cell > Run All** for a full end-to-end execution.

| Cell | Pipeline Stage | What Happens |
|------|---------------|-------------|
| **Cell 0** | Environment Setup | Imports all libraries, creates `data/` folder structure, initialises ChromaDB client and Anthropic client |
| **Cell 1** | Seed Data Initialisation | Populates `data/chapters/` with a History Ch1 content file and `data/pyq/` with a validated PYQ CSV — seeds the pipeline with real CBSE-pattern content for immediate end-to-end validation |
| **Cell 2** | Core Helper Functions | Defines `chunk_text()`, `extract_pdf_text()`, `ask_claude()`, `ocr_image()`, `retrieve_context()` — all pipeline utilities |
| **Cell 3** | Chapter Ingestion (Admin A1) | Reads chapter file, chunks with overlap, embeds each chunk, stores all in `chapter_content` ChromaDB collection |
| **Cell 4** | PYQ Ingestion (Admin A2) | Loads PYQ CSV, validates required schema, drops malformed rows, embeds all questions, stores in `pyq_store`, prints distribution matrix |
| **Cell 5** | Chapter Browser (Student F1) | Renders the full subject/chapter/sub-topic content library — shows what a student sees when browsing |
| **Cell 6** | Question Generator (Student F2) | Takes student config, fires two RAG queries, assembles Claude prompt, generates original CBSE-style practice questions |
| **Cell 7** | OCR Pipeline (Student F3) | Loads answer image from `data/answers/`, runs Tesseract, prints extracted text with word count |
| **Cell 8** | Answer Evaluator (Student F4) | Retrieves NCERT context via RAG, evaluates OCR text against textbook, returns structured JSON score report |
| **Cell 9** | Analytics Dashboard (Student F5) | Aggregates session history, renders 3 matplotlib charts, saves dashboard PNG, prints focus recommendations |
| **Cell 10** | Pipeline Summary | Prints full status of all pipeline stages + lists every file created during the run |

---

## 9. Pipeline Configuration

### Question Generator (Cell 6)

```python
SELECTED_SUBJECT   = "History"          # History | Geography | Civics | Economics
SELECTED_CHAPTER   = "Ch1"              # Ch1 through Ch8
SELECTED_SUBTOPIC  = "Napoleonic Code"  # Any sub-topic string, or None for full chapter
QUESTION_TYPE      = "Short Answer"     # MCQ | Short Answer | Long Answer | Conceptual
BLOOM_LEVEL        = "Analyze"          # Remember | Understand | Apply | Analyze | Evaluate | Create
NUM_QUESTIONS      = 3                  # 1-20
```

### Model Selection (Cell 0)

```python
MODEL = "claude-opus-4-5"     # Highest quality — recommended for evaluation
# MODEL = "claude-sonnet-4-5" # Faster, slightly lower quality
# MODEL = "claude-haiku-4-5"  # Fastest, good for quick iteration
```

### RAG Retrieval Depth

```python
# In Cell 6 — increase for broader context at cost of longer prompts
chapter_context = retrieve_context(chapter_col, rag_query, n_results=3)

# In Cell 8 — increase for more thorough evaluation grounding
eval_context = retrieve_context(chapter_col, "...", n_results=3)
```

---

## 10. Input Data Specifications

### Chapter Content Files

The chapter ingestion pipeline accepts both **PDF** and **plain text** files:

```
data/chapters/
+-- history_ch01.pdf         # NCERT History Chapter 1 PDF
+-- geography_ch03.pdf       # NCERT Geography Chapter 3 PDF
+-- ...
```

To ingest a chapter, update Cell 3:
```python
INGEST_FILE   = CHAPTER_DIR / "history_ch01.pdf"
SUBJECT       = "History"
CHAPTER_CODE  = "Ch1"
CHAPTER_NAME  = "The Rise of Nationalism in Europe"
```

### PYQ CSV Format

The PYQ ingestion pipeline validates this exact schema on import. Rows missing any required column or with invalid marks are flagged and excluded before indexing:

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `question_id` | string | Unique identifier | `H001` |
| `year` | integer | CBSE exam year | `2023` |
| `question_text` | string | Full question text | `Explain the significance of...` |
| `subject` | string | SST subject | `History` |
| `chapter` | string | NCERT chapter code | `Ch1` |
| `topic_name` | string | Sub-topic | `Napoleonic Code` |
| `question_type` | string | Format | `MCQ` / `Short Answer` / `Long Answer` |
| `bloom_level` | string | Bloom's taxonomy level | `Analyze` |
| `marks` | integer | Marks allocated | `3` |
| `question_length` | string | Expected length | `short` / `long` |

### Answer Images

```
data/answers/
+-- my_answer.png    # JPEG or PNG, any reasonable resolution
+-- ...
```

**Image quality tips for better OCR accuracy:**
- Shoot in good natural light or under a desk lamp
- Keep the page flat — no page curl at edges
- Avoid shadows across the writing
- 1-2 metres distance for a full notebook page works well
- Tesseract performs best on dark ink on white or cream paper

---

## 11. Component Reference

### `chunk_text(text, chunk_size=400, overlap=80)`
Splits raw text into overlapping word-boundary chunks. Returns a list of strings, filtering out fragments under 50 characters.

### `extract_pdf_text(pdf_path)`
Uses pypdf to read all pages of a PDF and concatenate extracted text. Returns a single string.

### `ask_claude(system_prompt, user_prompt, max_tokens=1500)`
Calls the Anthropic Messages API with a given system and user prompt. Returns the first text content block as a string.

### `ocr_image(image_path)`
Loads an image with Pillow and runs Tesseract OCR using the English language pack. Returns a stripped text string.

### `retrieve_context(collection, query, n_results=3)`
Queries a ChromaDB collection with a natural language query. Returns the top matching documents joined by separators as a single context string.

---

## 12. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `TesseractNotFoundError` | Tesseract binary not installed or not in PATH | Install Tesseract (see Section 7 Step 2) |
| `anthropic.AuthenticationError` | API key missing or invalid | Set `ANTHROPIC_API_KEY` environment variable |
| `ModuleNotFoundError: pypdf` | Python package not installed | `pip install pypdf` |
| ChromaDB dimension mismatch | Collection rebuilt with different embedding model | Delete `data/chromadb/` folder and re-run Cells 3 and 4 |
| `json.JSONDecodeError` in Cell 8 | Claude returned text instead of JSON | Check system prompt reached Claude; retry once |
| OCR returns garbled text | Poor image quality or unusual handwriting | Improve lighting; try `--psm 6` config in pytesseract |
| `KeyError` in PYQ query filter | `question_type` value not in ChromaDB metadata | Check PYQ CSV column values match the filter string exactly |
| Empty RAG results | Collection not yet populated | Run Cells 3 and 4 before running Cells 6 or 8 |

---

## Notes for Production Transition

This notebook validates every component of the production pipeline using the same logic, same API calls, same vector store schema, and same data formats that the production system will use. When moving to production:

- **ChromaDB** — swap for a managed vector DB (Pinecone, Weaviate, or pgvector on PostgreSQL)
- **In-memory content library** (Cell 5) — replace with a database query returning chapter metadata
- **Session history dict** (Cell 9) — replace with per-student database records
- **Jupyter cells** — wrap each pipeline stage in a FastAPI endpoint or Celery task
- **File-based image input** — replace with multipart form upload handler

The prompt logic, RAG retrieval patterns, chunking strategy, and evaluation JSON schema require no changes between this validation build and production.

---

*EduAI Study Assistant — Pipeline Validation Build v1.1 | March 2026*
