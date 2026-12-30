# YouTube RAG Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that helps
users find specific information from YouTube videos without
watching the entire video.

Built using Python, LangChain, Google Gemini and FAISS.

## Why This Project?

Imagine watching a two-hour YouTube video about Generative AI.

You want to know whether the instructor has discussed Vector
Databases and how they work.

The instructor might have discussed this topic for just two
minutes somewhere in the video.

Instead of watching the entire video, you can ask the chatbot
a question and get an answer based on the video transcript.

## Example

**User Question**

Does the instructor explain Vector Databases in this video?

**Sample Response**

Yes. The instructor explains how vector databases store
embeddings and help retrieve information based on semantic
similarity.

## What is RAG?

RAG stands for Retrieval-Augmented Generation.

It is a technique that retrieves relevant information from
an external knowledge source and provides it to a Large
Language Model (LLM) to generate an answer.

In this project, the YouTube video transcript acts as the
external knowledge source.

## RAG System Architecture

The following diagram illustrates how a YouTube video
transcript is processed, indexed and retrieved to
generate answers to user questions.

![RAG System Architecture](docs/RAG-system.png)

## How It Works

The RAG pipeline consists of four main stages.

### 1. Indexing

- Extract the YouTube video transcript.
- Split the transcript into smaller chunks.
- Convert each chunk into an embedding.
- Store the embeddings in a FAISS vector index.

### 2. Retrieval

- Accept the user's question.
- Convert the question into an embedding.
- Search for the most relevant transcript chunks.

### 3. Augmentation

- Combine the retrieved chunks with the user's question.
- Create a prompt containing the relevant context.

### 4. Generation

- Send the prompt to Google Gemini.
- Generate an answer using the retrieved information.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| JupyterLab | Development environment |
| LangChain | RAG pipeline orchestration |
| YouTube Transcript API | Extract video captions |
| Gemini Embedding 2 | Generate embeddings |
| FAISS | Vector storage and similarity search |
| Gemini 3.1 Flash-Lite | Generate answers |

## Project Documentation

| Topic | Documentation |
|---|---|
| Environment Setup | [Read More](docs/01-environment-setup.md) |
| Indexing | [Read More](docs/02-indexing.md) |
| Retrieval | [Read More](docs/03-retrieval.md) |
| Augmentation | [Read More](docs/04-augmentation.md) |
| Generation | [Read More](docs/05-generation.md) |
| LangChain Expression Language | [Read More](docs/06-lcel.md) |
| Troubleshooting | [Read More](docs/07-troubleshooting.md) |

## Getting Started

Follow the [Environment Setup Guide](docs/01-environment-setup.md).

Open the [Jupyter Notebook](rag-using-langchain.ipynb)
and execute the cells in sequence.

## Current Limitations

- Requires an accessible video transcript.
- Currently accepts a YouTube video ID.
- Currently configured for Hindi and English captions.
- Processes one video at a time.
- Does not preserve video timestamps.
- Does not maintain conversation history.
- Retrieval may miss relevant information.

## Future Improvements

- Direct YouTube URL support.
- Multilingual transcript selection.
- Timestamp-based answers.
- Multiple video support.
- Persistent vector storage.
- Conversational memory.
- Web or mobile application integration.

## Learning Resources

- [LangChain](https://docs.langchain.com/)
- [Google Gemini API](https://ai.google.dev/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [YouTube Transcript API](https://github.com/jdepoix/youtube-transcript-api)

## Acknowledgement

Inspired by the CampusX LangChain and RAG tutorials.
This implementation uses Google Gemini and FAISS.

## Author

Dileep Kumar Jaiswal

[GitHub](https://github.com/DileepDucs) |
[LinkedIn](https://www.linkedin.com/in/dileepj/)
