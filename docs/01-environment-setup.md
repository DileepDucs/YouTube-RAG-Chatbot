[Back to README](../README.md) · [Notebook](../rag-using-langchain.ipynb)

# 01 · Set up JupyterLab on macOS

The original Mac used Homebrew Python 3.15.2. Dependencies here are direct requirements, not a frozen environment. For a fresh clone, follow the [setup commands](../README.md#run-on-macos). For an existing project, keep your current environment.

```bash
cd ~/Documents/Learning/Projects/YouTube-RAG-Chatbot
source .venv/bin/activate
python --version
python -m pip install -r requirements.txt
python -m pip check
jupyter lab
```

Leave that Terminal tab running. Open the notebook in the browser. To verify the kernel, run this in a temporary cell.

```python
import sys
print(sys.executable)
```

The path should end with `YouTube-RAG-Chatbot/.venv/bin/python`. The browser displays the notebook while the kernel on your Mac executes the Python code.

## Configure Gemini

In a second Terminal tab, open the project folder and run `nano .env`. Enter the full key after `GOOGLE_API_KEY=`. Save with Control+O, Return, Control+X. Run the imports cell again. Never print the key or paste it into a notebook cell.

**Interview question — Why use a virtual environment?** It isolates package versions per project. A notebook can still use another interpreter, which is why we checked the kernel path.
