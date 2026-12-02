# ⚡ Day 03 — LCEL Chains & Test-Driven Prompts

**Domain:** Sweet Crumbs Home Bakery · **Notebook:** [`agenticAI_Day3.ipynb`](agenticAI_Day3.ipynb)

## Concepts
- **LCEL (LangChain Expression Language):** build a pipeline with `|`.
- **Prompt templates:** `ChatPromptTemplate` with a `MessagesPlaceholder("history")`.
- **Output parsers:** `StrOutputParser()` turns the model message into a plain string.
- **Evaluation:** test prompts with data, not by eye.

## What I built
1. A chain: `prompt | llm | StrOutputParser()` using `ChatGroq(model="openai/gpt-oss-120b", temperature=0.3)`.
2. A tiny test harness, `run_tests()`, that reads a CSV with `question` and `must_include` columns, calls the chain, and prints `PASS` / `FAIL` per row.
3. A first `create_agent(model=llm, tools=[], system_prompt=SYSTEM)` call, as a preview before tools arrive on Day 4.

## Takeaways
- Chains make prompts reusable and swappable.
- A CSV test file lets me change a prompt and immediately see what broke.
- An agent with no tools behaves like a chain, which is why Day 4 adds tools.

## Note
`run_tests()` reads `/content/test.csv` in Colab. Upload the sample `test.csv` from this folder (columns `question,must_include`) before running it.
