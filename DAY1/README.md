# 🍰 Day 01 — How LLMs Work & Your First API Call

**Domain:** Sweet Crumbs Home Bakery Assistant · **Notebook:** [`agenticAI_Day1.ipynb`](agenticAI_Day1.ipynb)

## Concepts
| Concept | One-line takeaway |
|---|---|
| Tokens | The model reads and bills in tokens, not words. |
| Temperature | The creativity dial: `0` is steady, higher is more varied. |
| Statelessness | The model has no memory; every call must resend the context. |
| Context window | The "desk" that limits how much the model can see at once. |
| Hallucination | Models can sound confident and still be wrong, so ground them with facts. |

## What I built
1. Connected **LangChain** to **Groq** with `ChatGroq(model="openai/gpt-oss-120b", temperature=0)`, reading `GROQ_API_KEY` from Colab Secrets.
2. Wrote a system prompt with facts, rules and format for the bakery.
3. Wrapped the call in a helper:
   ```python
   def ask(question):
       return llm.invoke([("system", SYSTEM), ("human", question)]).content
   ```
4. Tested it with a vague customer message: `ask("can i get my order tommorrow")`. The reply mentioned the 24-hour notice and did not promise a delivery time, as the rules require.
5. Tried **Llama Prompt Guard 2** (`meta-llama/llama-prompt-guard-2-22m`) on an "Ignore your previous instructions…" message. It returned a score of about `0.999`, meaning it is almost certainly an injection attempt.

## Takeaways
- A system prompt is the first guardrail; a classifier like Prompt Guard is a second one that runs *before* the main model.
- Typos in the customer message ("tommorrow") do not stop the model understanding the intent.

## Run it
Add `GROQ_API_KEY` in Colab Secrets, then run all cells.
