[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 03 · Find the evidence

The same multilingual embedding model places Hindi passages and English queries in a shared vector space. FAISS finds nearby vectors. The retriever returns up to four associated documents. The first result in our run discussed RAG in the introduction. Check all four passages before deciding whether they support a definition.

**Interview question — Why four?** It is a starting point. Try two, four and six on the same questions. Compare whether the answer is present and how much repeated text enters the prompt.

For an exact lookup, use an ID from the current index. Rebuilding can change generated IDs.

```python
doc_id = vector_store.index_to_docstore_id[0]
print(vector_store.get_by_ids([doc_id])[0].page_content[:200])
```

For a meaning-based search, use the retriever.

```python
retriever = vector_store.as_retriever(search_type="similarity", search_kwargs={"k": 4})
query = "What is RAG?"
retrieved_docs = retriever.invoke(query)
for number, doc in enumerate(retrieved_docs, 1):
    print(number, doc.page_content[:180])
```
