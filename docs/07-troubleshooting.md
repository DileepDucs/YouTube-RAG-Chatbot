[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 07 · Troubleshooting notes

| Symptom | What worked or what to check |
| --- | --- |
| Missing youtube_transcript_api or langchain_text_splitters | Check the kernel, then run `%pip install -r requirements.txt` inside the notebook. Restart the kernel and rerun from the top. |
| Tutorial uses get_transcript | With youtube-transcript-api 1.2.6, use an instance, `fetch()` and `part.text`. |
| langchain-community deprecation warning | The import worked during this run. The integration is a maintenance risk. Review [the migration notice](https://github.com/langchain-ai/langchain-community/issues/674) when upgrading. |
| Key loaded but API_KEY_INVALID | A nonempty variable only proves a value exists. We updated the key, reloaded the file with override enabled and recreated the embeddings client. The precise cause was unconfirmed. |
| Kernel restart leaves chunks undefined | Rerun earlier cells in order. The notebook saves code while Python variables live in the kernel. |
| Captions unavailable | Check the video ID and caption languages. Choose an accessible captioned video if needed. |
| Quota error | Check the project's limits before retrying. Avoid rebuilding the index for each question. |

## Isolate an embedding failure

After loading the key and importing the classes, try a single query before embedding all chunks.

```python
embeddings = GoogleGenerativeAIEmbeddings(model="gemini-embedding-2")
print(len(embeddings.embed_query("Hello World")))
```

The successful test returned 3072. This checks the embedding endpoint separately from FAISS and chat generation.

## Before publishing

Clear notebook outputs, inspect code for secrets and check `git status --short`. Never include the real .env file. If a secret is already in Git history, revoke it and replace it.
