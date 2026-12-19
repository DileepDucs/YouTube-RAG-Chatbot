[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 06 · Compose the pipeline with LCEL

LangChain Expression Language uses the pipe operator to pass output into the next runnable. The parallel stage passes the same question to two branches.

| Component | Output |
| --- | --- |
| Retriever and RunnableLambda | One string containing the retrieved excerpts |
| RunnablePassthrough | The original question |
| RunnableParallel | A dictionary with context and question |
| PromptTemplate | A formatted prompt |
| ChatGoogleGenerativeAI | An assistant message |
| StrOutputParser | Plain text |

**Interview question — What happens on each call?** The chain embeds the new question, searches locally, formats a prompt and asks Gemini for a reply. It carries no prior turns. A follow-up such as “Why?” needs a self-contained question or an added history mechanism.

```python
parallel_chain = RunnableParallel({
    "context": retriever | RunnableLambda(format_docs),
    "question": RunnablePassthrough()
})
main_chain = parallel_chain | prompt | llm | parser
```

```python
question = "What are we building in this video?"
print(main_chain.invoke(question))
```
