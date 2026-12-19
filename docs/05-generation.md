[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 05 · Generate and check the reply

Gemini reads the assembled prompt. A low temperature aims for more consistent wording. The parser extracts the reply as text.

| Test | What to inspect |
| --- | --- |
| What are we building in this video? | Does the reply describe the project using the introduction? |
| What is RAG? | Is a definition actually present in the retrieved passages? |
| What is the instructor’s favourite restaurant? | Does the model acknowledge missing evidence? |

**Interview question — How do you debug a poor answer?** Inspect the retrieved text first. If evidence is absent, review the captions, chunk boundaries and search. If evidence is present, examine the prompt and the generated claims.

```python
llm = ChatGoogleGenerativeAI(model="gemini-3.1-flash-lite", temperature=0.2)
parser = StrOutputParser()
response = llm.invoke(final_prompt)
print(parser.invoke(response))
```
