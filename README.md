# LANTA — Thai Parliamentary Meeting Minutes Summarization

An LLM-powered, query-based abstractive summarization system developed for the **AI Thailand Benchmark Programs 2026**.

The system processes Thai parliamentary committee meeting minutes, retrieves relevant paragraphs based on user queries, and generates concise abstractive answers with paragraph-level source citations.

## Achievement

**Top 11 Nationwide | AI Engineer Award**

AI Thailand Benchmark Programs 2026 — May 2026

| Evaluation Metric | Score |
|---|---:|
| Overall Score | **0.673** |
| Semantic Similarity | 0.838 |
| ROUGE-L | 0.476 |
| Citation IoU | 0.645 |

*Achieved using open-weight models under a 30-minute GPU inference constraint.*

## Project Overview

LANTA is designed to address the challenge of extracting accurate and relevant information from lengthy Thai parliamentary meeting minutes.

Instead of generating summaries from entire documents, the system uses a query-based approach to identify relevant content before generating an abstractive response.

Key capabilities:

- **Query-based Retrieval:** Finds relevant paragraphs based on the semantic meaning of user queries.
- **Abstractive Generation:** Generates natural-language answers rather than simply extracting existing sentences.
- **Source Attribution:** Associates generated answers with paragraph-level references to improve traceability.
- **Asynchronous Inference:** Processes multiple queries concurrently while controlling GPU memory usage.

## System Architecture

The system is implemented using a LangGraph workflow consisting of two main processing stages.

```mermaid
flowchart TD
    A["User Query + Document ID"] --> B["Agent A: Retriever"]
    B --> C["Embedding-based Retrieval"]
    C --> D["Relevant Paragraphs"]
    D --> E["Agent B: Generator"]
    E --> F["Abstractive Answer"]
    E --> G["Paragraph-level References"]
    F --> H["Structured Output"]
    G --> H
```

### Processing Pipeline

**1. Agent A — Retriever**

- Processes the input query.
- Uses semantic embeddings to identify relevant paragraphs.
- Incorporates neighboring paragraph context to preserve contextual information.
- Passes retrieved information to the generation stage.

**2. Agent B — Generator**

- Receives the retrieved contextual information.
- Generates a query-focused abstractive answer.
- Produces paragraph-level references associated with the generated response.

**3. Execution and Resource Management**

- Uses asynchronous execution with Python `asyncio`.
- Implements `Semaphore` to control concurrent inference requests.
- Collects generated answers and source references.
- Exports structured predictions into CSV format.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM Orchestration | LangGraph |
| AI Architecture | Retrieval-Augmented Generation (RAG-style pipeline) |
| Semantic Retrieval | Text Embeddings |
| Data Processing | Pandas, JSON |
| Asynchronous Processing | asyncio, Semaphore |
| Output | CSV |

## Engineering Challenges

- Building a query-based retrieval and generation pipeline for Thai-language parliamentary documents.
- Maintaining contextual relevance while retrieving individual paragraphs.
- Providing paragraph-level source attribution for generated answers.
- Optimizing concurrent GPU inference under a strict 30-minute execution limit.
- Balancing semantic relevance, answer quality, and citation accuracy.

## Project Structure

```text
lanta-LLM-summarization/
│
├── data/                   # Dataset and related data
├── run/                    # Retrieval and generation components
├── trainer/                # Training components
│
├── graph.py                # LangGraph workflow definition
├── state.py                # Shared graph state
├── main.py                 # Main execution pipeline
│
├── requirements.txt        # Python dependencies
├── pyproject.toml           # Project configuration
└── README.md
```

## Competition

**AI Thailand Benchmark Programs 2026**

A nationwide AI benchmarking competition focused on evaluating AI system capabilities through standardized tasks and evaluation metrics.

**Achievement:** Top 11 of approximately 200 participating teams nationwide, receiving the AI Engineer Award.

---

*Developed as a team project for AI Thailand Benchmark Programs 2026.*
