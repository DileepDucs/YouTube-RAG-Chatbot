# YouTube RAG Chatbot

Ask an English question about a Hindi YouTube video. This Jupyter notebook retrieves four passages from the captions and asks Gemini to answer in English using those passages.

**[Open the notebook](rag-using-langchain.ipynb)** · [Mac setup](docs/01-environment-setup.md) · [Troubleshooting](docs/07-troubleshooting.md)

## Try one question

> What are we building in this video?

An example answer based on the introduction is “The instructor builds a YouTube question-answering system using LangChain and retrieval-augmented generation.”

This is an illustrative answer. The model's wording and the passages it retrieves can vary. Try asking “What is the instructor’s favourite restaurant?” to check whether the assistant declines to guess when the evidence is missing.

## How it works

Index the captions once per notebook session. Each new question reuses the same in-memory FAISS index.

```mermaid
flowchart TD
    A[YouTube captions] --> B[Split into overlapping chunks]
    B --> C[Gemini document embeddings]
    C --> D[FAISS index on Mac]
    Q[English question] --> E[Gemini query embedding]
    E --> F[Similarity search]
    D --> F
    F --> G[Four transcript passages]
    G --> H[Prompt]
    Q --> H
    H --> I[Gemini Flash-Lite]
    I --> J[English answer]
```

## What the first run showed

On the [CampusX tutorial](https://www.youtube.com/watch?v=J5_-l7WIO_w), the English question “What is RAG?” returned Hindi passages. The first passage mentions a definition in a previous lesson. A relevant match alone doesn't prove that it answers the question.

| Measurement | Observed value |
| --- | ---: |
| Maximum chunk size | 1,000 characters |
| Target overlap | 200 characters |
| Documents / indexed vectors | 51 / 51 |
| Dimensions per vector | 3,072 |
| Passages per query | 4 |

Caption edits, other videos and model changes can affect these numbers.

## Run on macOS

```bash
git clone https://github.com/DileepDucs/YouTube-RAG-Chatbot.git
cd YouTube-RAG-Chatbot
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp -n .env.example .env
nano .env
```

Set `GOOGLE_API_KEY` in `.env` using your own [Google AI Studio key](https://aistudio.google.com/apikey). Save, run `jupyter lab`, open the notebook and execute cells from the top with **Shift + Enter**.

The notebook sends caption text and questions to Google. Use public material and check your project's quotas and billing before running. No OpenAI key is needed.

## Learning guide

| Stage | Question |
| --- | --- |
| [01 · Environment](docs/01-environment-setup.md) | Which Python interpreter runs the notebook? |
| [02 · Indexing](docs/02-indexing.md) | How do captions become searchable vectors? |
| [03 · Retrieval](docs/03-retrieval.md) | Why can an English query find Hindi passages? |
| [04 · Augmentation](docs/04-augmentation.md) | What evidence does the model actually receive? |
| [05 · Generation](docs/05-generation.md) | How do we evaluate the answer? |
| [06 · LCEL](docs/06-lcel.md) | How does one call run the pipeline? |
| [07 · Troubleshooting](docs/07-troubleshooting.md) | How do we isolate failures? |

## Scope and credit

A learning project by [Dileep Kumar Jaiswal](https://github.com/DileepDucs), following [CampusX, LangChain video 15](https://www.youtube.com/watch?v=J5_-l7WIO_w). This version uses local JupyterLab, Gemini embeddings and Gemini generation. It handles one captioned video at a time. Questions are independent. It has no conversation memory, visual analysis or timestamp citations.
