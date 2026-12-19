[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 02 · Turn captions into an index

The [YouTube transcript client](https://github.com/jdepoix/youtube-transcript-api) takes the video ID after `v=`. It tries Hindi captions first, then English. This selects an available language without translating the captions. Joining the snippets discards timestamps.

The splitter looks for natural text boundaries before splitting smaller units. A chunk can be shorter than 1,000 characters. Up to 200 characters can overlap so that a sentence near a boundary has context. More overlap can increase embedding work and duplicate passages.

Gemini maps each document to a numerical vector. FAISS stores the vectors locally, and LangChain associates them with the source documents. Our run produced 51 vectors of 3,072 dimensions each. Restarting the kernel clears the in-memory index.

**Interview question — Why index once?** Every new question needs a query vector. Unchanged documents can reuse their existing vectors. Rebuild the index when changing the source, splitter or embedding model.

```python
video_id = "J5_-l7WIO_w"
captions = YouTubeTranscriptApi().fetch(video_id, languages=["hi", "en"])
transcript = " ".join(part.text for part in captions).strip()
if not transcript:
    raise ValueError("Empty transcript. Choose another captioned video.")
print(transcript[:300])
```

```python
splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.create_documents([transcript], metadatas=[{"video_id": video_id}])
print("Chunks:", len(chunks))
```

```python
embeddings = GoogleGenerativeAIEmbeddings(model="gemini-embedding-2")
vector_store = FAISS.from_documents(chunks, embeddings)
print("Vectors:", vector_store.index.ntotal, "Dimensions:", vector_store.index.d)
assert vector_store.index.ntotal == len(chunks)
```
