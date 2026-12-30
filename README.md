# YouTube RAG Chatbot

**Find the two minutes you need in a two-hour video.**

Imagine you have a long lecture on linear regression. You want to know whether the instructor explained gradient descent and what example they used. Searching the title tells you very little. Watching the entire lecture takes two hours.

This notebook makes the video’s captions searchable. Ask a question and it retrieves passages that may contain the answer. Gemini uses those passages to write a reply.

[Start with the English tutorial](docs/00-understand-rag.md) · [Run the notebook](docs/01-environment-setup.md) · [Open the code](rag-using-langchain.ipynb)

## Try a question

> Does the instructor explain how gradient descent works, or just mention it?

In the supplied CampusX **theory lesson**, the instructor uses gradient descent as an example of something a student might search for in another lecture. That shows a mention. It does not supply a worked explanation of the algorithm. This is a reading of the transcript, not a recorded Gemini response.

## How the search works

![Caption chunks become a local index. A question retrieves passages for the answer.](docs/images/rag-system.png)

1. **Index once.** Fetch captions, split them into overlapping passages and use Gemini to represent each passage as numbers. FAISS indexes those vectors locally.
2. **Retrieve.** Represent the question the same way and find up to four nearby passages.
3. **Augment.** Combine their original text with the question and instructions.
4. **Generate.** Ask Gemini to answer from that evidence. Inspect the passages if the answer is unclear.

## Run it

1. Follow the [macOS setup guide](docs/01-environment-setup.md). You need a Google API key and an accessible captioned video.
2. In section 1a of the notebook, set `video_id` to the value after `v=` in a standard YouTube link, stopping before any `&`. Use the ID alone. The sample notebook video may differ from the theory lesson.
3. Run the cells in order. Edit `question` in section 6 for each new question. To inspect the evidence, edit `query` in section 2 and rerun sections 2–4.

## Scope

The idea works across languages when suitable captions and models are available. This notebook requests Hindi captions first and English second, then asks for an English answer. The transcript client selects an available track. The notebook does not translate the full video, analyse images, preserve timestamps or remember earlier turns.

The index lives in memory. Google receives the caption chunks for embedding and each question for search. Generation sends the question and selected excerpts. Use content you can share and check [pricing](https://ai.google.dev/gemini-api/docs/pricing) before running.

## Learning path

| Guide | Question |
| --- | --- |
| [00 · Understand RAG](docs/00-understand-rag.md) | Why does the chatbot need a transcript? |
| [01 · Setup](docs/01-environment-setup.md) | How do I run the project? |
| [02 · Indexing](docs/02-indexing.md) | How do captions become searchable? |
| [03 · Retrieval](docs/03-retrieval.md) | Which passages did the search find? |
| [04 · Augmentation](docs/04-augmentation.md) | What goes into the prompt? |
| [05 · Generation](docs/05-generation.md) | How can I check the answer? |
| [06 · LCEL](docs/06-lcel.md) | How does one call connect the steps? |
| [07 · Troubleshooting](docs/07-troubleshooting.md) | What should I rerun? |
| [08 · Practice](docs/08-practice.md) | Can I test my understanding without an API key? |
| [09 · Improvements](docs/09-improvements.md) | How could I add clickable timestamps? |

Project by [Dileep Kumar Jaiswal](https://github.com/DileepDucs), inspired by the CampusX RAG lessons and [practical tutorial](https://www.youtube.com/watch?v=J5_-l7WIO_w).
