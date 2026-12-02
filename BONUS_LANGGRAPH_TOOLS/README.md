# 🔧 Bonus B — LangGraph Chatbot with Tools

**Notebook:** [`Langgraph_Chatbot_With_Tools.ipynb`](Langgraph_Chatbot_With_Tools.ipynb)

## What I built
- A `State` with a `messages` list using the `add_messages` reducer.
- A **Wikipedia** tool (`WikipediaQueryRun`, top 1 result, 300 characters). An arXiv tool is also defined but only Wikipedia is attached.
- `ChatGroq(model="openai/gpt-oss-120b")` with `llm.bind_tools(...)`.
- Graph: `START → chatbot → (tools_condition) → tools → chatbot`, using the prebuilt `ToolNode` and `tools_condition`.
- Tests: a greeting ("Hi there! My name is Rajesh") that needs no tool, and "what is RLHF" that triggers a lookup.

## Takeaways
- The model decides whether a tool is needed; the graph just follows the routing.
- The loop back from `tools` to `chatbot` lets the model read the tool result and write the final answer.
- Without a checkpointer the bot forgets earlier turns. Day 5's `InMemorySaver` shows how to fix that.
- On Python 3.13 the legacy `arxiv`/`feedparser` packages need a small `cgi` compatibility patch, included in the notebook.
