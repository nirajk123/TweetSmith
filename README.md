# TweetSmith

TweetSmith is a small experiment that uses LangChain / LangGraph to build a simple message-based state graph for generating and reflecting on short tweets.

What it contains
- `main.py` — example graph that wires two chains (`generate_chain` and `reflect_chain`) and invokes them iteratively.
- `chains.py` — chain implementations used by the graph (not shown here).

Quick start (PowerShell)

```powershell
cd D:\Code\TweetSmith
python -m pip install -r requirements.txt   # if there is a requirements file
# Create a .env with any provider keys your chains need (e.g. OPENAI_API_KEY)
# Then run the example
python .\main.py
```

Notes
- `main.py` uses `langchain_core.messages.BaseMessage` and `HumanMessage` for the message objects and LangGraph to define the state schema.
- Ensure your Python environment has the required dependencies (LangChain / LangGraph / your LLM client). If you'd like, I can create a `pyproject.toml` or `requirements.txt` for this folder.

If you want a runnable demo with a pinned dependency set or a small README example of the chains implementation, tell me which LLM provider you prefer and I can add it.
