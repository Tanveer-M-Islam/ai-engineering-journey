# AI Engineering Journey

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-LLM%20Applications-1C3C3C)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Workflows-249B77)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E)

A structured, hands-on learning journey focused on building practical Generative AI and LLM-powered applications. This repository documents my progression from Python and API fundamentals to retrieval-augmented generation, AI agents, LLM fine-tuning, multimodal applications and production-oriented AI system design.

Rather than focusing only on theory, the journey combines technical notes, coding exercises and progressively more complex mini-projects.

**Learning scope:** Day 1–95 · 88 day-specific notes · 11 mini-project directories.

## Learning roadmap

| Days | Focus | Topics and practical skills |
|---|---|---|
| 1–14 | AI engineering foundations | Python, APIs, FastAPI, prompt engineering, structured output, streaming, chat memory and tool calling |
| 15–28 | RAG foundations | Embeddings, chunking, semantic search, FAISS, persistent indexes, conversational RAG and PDF ingestion |
| 29–42 | Advanced retrieval and LangChain | Multi-document retrieval, source tracking, query expansion, multi-query retrieval, reranking, hybrid search, LCEL and retrieval chains |
| 43–60 | AI agents and orchestration | ReAct, multi-step tools, intent routing, LangGraph, state, conditional edges, agentic RAG, structured decisions and human approval |
| 61–70 | LLM training and adaptation | Transformers, tokenization, dataset preparation, fine-tuning, LoRA, QLoRA, instruction tuning and hyperparameters |
| 71–80 | Evaluation and inference optimization | Adapter evaluation, alignment, preference optimization, hallucination evaluation, model merging, quantization and serving concepts |
| 81–85 | LLM application serving | FastAPI, streaming, production-oriented APIs, observability and cost optimization |
| 86–90 | Multimodal AI | Vision-language models, image understanding, speech-to-text, text-to-speech and multimodal pipelines |
| 91–95 | AI system design | LLM security, responsible AI guardrails, evaluation, observability, optimization and system architecture |

Browse the [learning notes](notes/) and [hands-on exercises](practice/) for individual lessons. The numbered roadmap includes project and review days, so not every day has a separate note or practice directory.

## Project portfolio

| # | Project | What it demonstrates |
|---|---|---|
| 01 | [FastAPI Summarizer](projects/01-fastapi-summarizer/) | API routing, validation, structured responses and a simple rule-based text summarization baseline |
| 02 | [Student Assistant Agent](projects/02-student-assistant-agent/) | Local LLM interaction, conversation memory, streaming and structured tool calling |
| 03 | [Enterprise PDF Assistant](projects/03-enterprise-pdf-assistant/) | PDF ingestion, embeddings, FAISS retrieval and document-grounded question answering |
| 04 | [AI Knowledge Base Assistant](projects/04-ai-knowledge-base-assistant/) | LangChain-based RAG, top-k retrieval and source display |
| 05 | [Smart University Assistant](projects/05-smart-university-assistant/) | Multi-document search, query expansion, multi-query retrieval, reranking and source tracking |
| 06 | [AI Assistant](projects/06-ai-assistant/) | LangChain LCEL, conversational memory and grounded RAG |
| 07 | [Campus AI Copilot](projects/07-ai-copilot/) | Intent routing, general chat, RAG, tool calling and modular application architecture |
| 08 | [Agentic RAG Assistant](projects/08-agentic-rag-assistant/) | LangGraph orchestration, retrieval tools, Ollama embeddings, FAISS and checkpoint memory |
| 09 | [First LLM Fine-Tuning](projects/09-first-llm-finetuning/) | JSONL dataset preparation, DistilGPT2 fine-tuning, evaluation and generation with Hugging Face |
| 10 | [LoRA Fine-Tuning](projects/10-lora-finetuning/) | Parameter-efficient fine-tuning with PEFT, adapter training and evaluation |
| 11 | [Multimodal AI Application](projects/11-multimodal-ai-application/) | Speech recognition with Whisper, LLaVA image understanding and pyttsx3 speech synthesis |

## Selected project architectures

### Campus AI Copilot

A modular CLI assistant that combines general conversation, tool execution and document retrieval.

```mermaid
flowchart TD
    A[User question] --> B[LLM intent router]
    B -->|Chat| C[Conversational LLM]
    B -->|Tool| D[Tool-calling agent]
    B -->|RAG| E[FAISS retrieval]
    D --> F[Date, time and calculator tools]
    E --> G[Relevant document context]
    G --> H[Grounded LLM answer]
    C --> I[Response]
    F --> I
    H --> I
    J[Conversation memory] --- C
    J --- D
```

[Explore the Campus AI Copilot project](projects/07-ai-copilot/).

### Retrieval-Augmented Generation

```mermaid
flowchart LR
    A[Documents] --> B[Chunking]
    B --> C[Embeddings]
    C --> D[FAISS index]
    E[User query] --> F[Query embedding]
    F --> D
    D --> G[Relevant context]
    G --> H[LLM]
    H --> I[Grounded response]
```

The repository explores both foundational RAG and advanced retrieval techniques, including query expansion, source tracking and reranking.

### Multimodal AI application

```mermaid
flowchart LR
    A[Audio question] --> B[Whisper STT]
    B --> C[Text question]
    D[Image] --> E[LLaVA via Ollama]
    C --> E
    E --> F[Text answer]
    F --> G[pyttsx3 TTS]
    G --> H[Spoken response]
```

[Explore the multimodal project](projects/11-multimodal-ai-application/).

## Tools and technologies

| Area | Tools and concepts |
|---|---|
| Programming and APIs | Python, FastAPI, Pydantic, JSON, REST-style APIs |
| LLM applications | Ollama, LangChain, prompt templates, structured output, streaming |
| Retrieval | FAISS, Sentence Transformers, Hugging Face embeddings, chunking and semantic search |
| AI agents | LangGraph, LangChain agents, tool calling, state, memory and routing |
| Model adaptation | PyTorch, Hugging Face Transformers, Datasets, PEFT, LoRA and QLoRA |
| Multimodal | Whisper, LLaVA, pyttsx3 |
| AI engineering practices | Evaluation, observability, caching, security, guardrails and cost/latency optimization |

## Repository structure

```text
ai-engineering-journey/
├── notes/                 # Daily and weekly learning notes
├── practice/              # Topic-specific coding exercises
├── projects/              # 11 practical mini-projects
│   ├── 01-fastapi-summarizer/
│   ├── 02-student-assistant-agent/
│   ├── 03-enterprise-pdf-assistant/
│   ├── 04-ai-knowledge-base-assistant/
│   ├── 05-smart-university-assistant/
│   ├── 06-ai-assistant/
│   ├── 07-ai-copilot/
│   ├── 08-agentic-rag-assistant/
│   ├── 09-first-llm-finetuning/
│   ├── 10-lora-finetuning/
│   └── 11-multimodal-ai-application/
├── resume/
├── requirements.txt
└── README.md
```

## Getting started

The repository is a collection of independent exercises and projects, not a single installable application. Choose a project and use its local requirements file and instructions where available.

### 1. Clone the repository

```bash
git clone https://github.com/Tanveer-M-Islam/ai-engineering-journey.git
cd ai-engineering-journey
```

### 2. Run Campus AI Copilot (example)

Install [Ollama](https://ollama.com/) and ensure its local service is running. Download the Llama 3.2 model used by this project:

```bash
ollama pull llama3.2
cd projects/07-ai-copilot
python -m venv .venv
```

Activate the virtual environment:

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies, build the vector index and start the CLI:

```bash
python -m pip install -r requirements.txt
python build_index.py
python app.py
```

The embedding model (`sentence-transformers/all-MiniLM-L6-v2`) may be downloaded on first use. Try asking about scholarships, available courses, today's date or a simple multiplication question.

### 3. Explore the other modules

- For the FastAPI summarizer, enter `projects/01-fastapi-summarizer`, install its requirements and run `uvicorn app.main:app --reload`. The interactive API docs are available at `http://127.0.0.1:8000/docs`.
- For the agentic RAG assistant, install its project requirements and pull both `llama3.2` and `nomic-embed-text` with Ollama before running `app.py` from its directory.
- For fine-tuning experiments, use the corresponding project requirements and check hardware and model-download prerequisites.
- For multimodal experiments, ensure the necessary local vision model and audio dependencies are available.

Use a separate environment for each project to avoid incompatible dependencies. The root requirements file is a broader environment snapshot and is not required for every project. Keep API keys and credentials in local environment variables or ignored files, never in source control. Only load trusted serialized indexes and model files.

## Learning outcomes

This journey demonstrates practical experience with:

- Designing LLM-powered applications and APIs.
- Building document-grounded question-answering systems with semantic retrieval.
- Developing tool-using agents and stateful workflows.
- Exploring LLM training, parameter-efficient adaptation and evaluation.
- Connecting speech, image and text processing components.
- Understanding trade-offs between quality, latency, cost, safety and reliability in AI systems.

## Project status and limitations

The code and notes are educational experiments and portfolio prototypes. Some modules illustrate production-oriented patterns, but this does not imply production deployment, comprehensive testing, or validated performance. Individual examples may require dependency updates, model downloads or hardware-specific configuration. Setup commands are based on the repository's code and documentation; they have not been executed as part of this README update.

## Author

[**Tanveer-M-Islam**](https://github.com/Tanveer-M-Islam)

