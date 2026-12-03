# 📓 24B11EC169 · My Agentic AI Journey · Hands-on Lab Notebook

> *"Documenting daily implementations, prompt designs, and agent architectures from the ground up."*

Welcome! 👋 This repository is my personal collection of daily lab exercises, code walkthroughs, and architectural experiments built during the **Agentic AI Series**. Every day builds on the last, starting from a single API call and ending with a multi-agent team on Telegram for a home bakery.

---

## 🗺️ Sprints & Milestones

### 🍰 Day 01 — How LLMs Work & Your First API Call

- **Domain:** Sweet Crumbs Home Bakery Assistant
- **Key Learnings:**
  * Understanding tokens, temperature, the context window, and why LLM APIs are stateless.
  * Setting up fast inference with LangChain and the Groq Cloud API (`ChatGroq`, `openai/gpt-oss-120b`).
  * Writing a first system prompt (facts, rules, format) and wrapping it in a reusable `ask()` helper.
  * Screening a prompt-injection attempt with Meta's Llama Prompt Guard before it reaches the main model.
- **Direct Access:** [Read Day 1 Lab Notes ➔](DAY1/README.md) · [Open Day 1 Notebook ➔](DAY1/agenticAI_Day1.ipynb)

---

### 📦 Day 02 — Prompts, Memory & the Python Agents Need

- **Domain:** Sweet Crumbs Home Bakery Chatbot
- **Key Learnings:**
  * Message roles and the **4-Pillar system prompt** (Role, Facts, Rules, Format).
  * Calling Groq through the OpenAI SDK by changing only `base_url`.
  * Turning customer chat into typed, JSON-friendly order records (`dict`, `json.dumps` / `json.loads`).
  * Python essentials for agents: type hints, docstrings, decorators, and `try / except`.
  * Building a hand-made chat loop that remembers history and fails politely on `RateLimitError`.
- **Direct Access:** [Read Day 2 Lab Notes ➔](DAY2/README.md) · [Open Day 2 Notebook ➔](DAY2/agenticAI_Day2.ipynb)

---

### ⚡ Day 03 — LCEL Chains & Test-Driven Prompts

- **Domain:** Sweet Crumbs Home Bakery
- **Key Learnings:**
  * Refactoring raw message lists into composable **LCEL** chains (`prompt | llm | StrOutputParser()`).
  * Using `ChatPromptTemplate` with `MessagesPlaceholder` for conversation history.
  * Moving from "it looks fine" to objective testing with a CSV of questions and `must_include` assertions (`run_tests()`).
  * A first look at `create_agent` before tools are added.
- **Direct Access:** [Read Day 3 Lab Notes ➔](DAY3/README.md) · [Open Day 3 Notebook ➔](DAY3/agenticAI_Day3.ipynb)

---

### 🛠️ Day 04 — Tools, Structured Output & Google Sheets

- **Domain:** Sweet Crumbs Autonomous Ordering
- **Key Learnings:**
  * Turning plain Python functions into model-callable tools with `@tool` (`get_price`, `is_open`, `log_order`).
  * Learning that the docstring is the model's manual for choosing a tool.
  * Enforcing a **Pydantic** `Order` schema (`Literal` menu items, `qty >= 1`) so messy chat becomes clean records.
  * Saving confirmed orders to a live Google Sheet with `gspread`.
  * Running a multi-turn agent with `create_agent` and inspecting the message trace.
- **Direct Access:** [Read Day 4 Lab Notes ➔](DAY4/README.md) · [Open Day 4 Notebook ➔](DAY4/agenticAI_Day4.ipynb)

---

### 🧠 Day 05 — Memory & RAG

- **Domain:** Sweet Crumbs Single Agent with Policies
- **Key Learnings:**
  * Separating concurrent customers with LangGraph's `InMemorySaver` and a unique `thread_id` per chat.
  * Storing 12 bakery policies and FAQs as embeddings in **ChromaDB** for semantic search.
  * Exposing retrieval as a `search_faq` tool so the agent answers policy questions only from retrieved facts.
  * Combining memory + RAG + tools in one complete single agent.
- **Direct Access:** [Read Day 5 Lab Notes ➔](DAY5/README.md) · [Open Day 5 Notebook ➔](DAY5/agenticAI_Day5.ipynb)

---

### 🔀 Day 06 — Workflows, Planning & LangGraph

- **Domain:** Sweet Crumbs Multi-Path Router
- **Key Learnings:**
  * Workflows vs. agents, and when a fixed path beats a free-roaming agent.
  * Building a `StateGraph` with a shared `TypedDict` state (`message`, `intent`, `reply`).
  * Classifying intent with `with_structured_output` into `order`, `faq`, or `other`.
  * Routing with conditional edges to two specialist agents (`faq_agent`, `order_agent`) and a free, no-LLM `other` node.
  * Drawing the graph as a diagram and streaming each step with `stream_mode="updates"`.
- **Direct Access:** [Read Day 6 Lab Notes ➔](DAY6/README.md) · [Open Day 6 Notebook ➔](DAY6/agenticAI_Day6.ipynb)

---

### 🧑‍⚖️ Day 07 — VS Code, Hand-offs & Owner Approval

- **Domain:** Sweet Crumbs two-role graph with owner approval · **Runs in VS Code**
- **Key Learnings:**
  * Moving from Colab to a real project: `.venv`, `.env`, `requirements.txt` and `.gitignore` before the first commit.
  * When to split an agent, and handing work between roles through a validated `Order` in the shared state.
  * Checkpoints and `interrupt()`: the graph pauses for the owner's yes/no and resumes with `Command(resume=...)`.
  * Saving only approved orders to `data/orders.csv`.
- **Direct Access:** [Read Day 7 Lab Notes ➔](DAY7/README.md) · [Open Day 7 Code ➔](DAY7/graph.py)

---

### 👥 Day 08 — An AI Workforce with a Supervisor

- **Domain:** Sweet Crumbs Marketing + Sales & Support + Operations
- **Key Learnings:**
  * Designing roles from the owner's problems, with role cards and a shared-state contract (one writer per key).
  * The **supervisor pattern**: code rules first, model judgement second.
  * Keeping loops safe with `recursion_limit` and `GraphRecursionError`.
  * Logging every decision to `team.log`, from enquiry to quote to approval to invoice.
- **Direct Access:** [Read Day 8 Lab Notes ➔](DAY8/README.md) · [Open Day 8 Code ➔](DAY8/team.py)

---

### 🚀 Day 09 — Capstone: Your Team Meets the Real World

- **Domain:** Sweet Crumbs on Telegram, Google Sheets and Gmail
- **Key Learnings:**
  * The Adapter idea: the Day 8 team stays unchanged while `bot.py`, Sheets and Gmail plug in around it.
  * A Telegram bot with handlers, `async` / `await`, and `asyncio.to_thread` for the slow team run.
  * Owner approval with inline **Approve / Decline** buttons identified by chat ID.
  * Google Sheets through a service account and Gmail through an App Password, with a CSV fallback.
- **Direct Access:** [Read Day 9 Lab Notes ➔](DAY9/README.md) · [Open Day 9 Code ➔](DAY9/bot.py)

---

## 🎁 Bonus Labs

### 📄 Bonus A — PDF RAG with FAISS & OCR
- Extracts text from any PDF with **PyMuPDF**, falling back to **Tesseract OCR** for scanned pages.
- Chunks text (500 characters, 100 overlap), embeds with `all-MiniLM-L6-v2`, indexes with **FAISS**, and answers through Groq using *only* the retrieved context.
- Also compares embedding sizes of `all-MiniLM-L6-v2` and `all-mpnet-base-v2`.
- **Direct Access:** [Read Notes ➔](BONUS_RAG/README.md) · [Open Notebook ➔](BONUS_RAG/RAG-2.ipynb) · [RAG Walkthrough (HTML) ➔](BONUS_RAG/RAG_Working.html)

### 🔧 Bonus B — LangGraph Chatbot with Tools
- A graph-based chatbot where the LLM decides when to call a **Wikipedia** tool, using `ToolNode` and `tools_condition`.
- **Direct Access:** [Read Notes ➔](BONUS_LANGGRAPH_TOOLS/README.md) · [Open Notebook ➔](BONUS_LANGGRAPH_TOOLS/Langgraph_Chatbot_With_Tools.ipynb)

---

## 💡 How to Run the Code

### 🔹 Running in Google Colab (Zero-Setup Method)

1. Open any notebook link above directly in **Google Colab**.
2. Open the **Secrets (🔑)** panel on the left sidebar.
3. Add `GROQ_API_KEY` (free from [console.groq.com](https://console.groq.com/)) and toggle **Notebook access** to **ON**.
4. Select **Runtime ➔ Run all** (`Ctrl + F9`).
5. For Day 4, also approve the Google sign-in prompt so the notebook can create the Orders sheet.

> **Days 7–9** run in VS Code, not Colab. Each of those folders has its own `requirements.txt` and `.env.example`; see the day's README.

### 🔹 Running Locally

```bash
# 1. Clone repository
git clone https://github.com/<your-username>/24B11EC169_DriveReady_OPC_2026.git
cd 24B11EC169_DriveReady_OPC_2026

# 2. Configure environment
cp .env.example .env
# (Insert your GROQ_API_KEY inside .env)

# 3. Install packages & start
pip install langchain langchain-groq langgraph chromadb gspread openai pydantic \
            sentence-transformers faiss-cpu pymupdf pytesseract pillow \
            langchain-community wikipedia python-dotenv python-telegram-bot
jupyter notebook
```

> The notebooks read the key with Colab's `userdata.get(...)`. Locally, replace that line with `os.environ["GROQ_API_KEY"]` (or `dotenv`).

---

## 📂 Project Organization

- **`DAY1/`** — `agenticAI_Day1.ipynb` · `README.md`
- **`DAY2/`** — `agenticAI_Day2.ipynb` · `README.md`
- **`DAY3/`** — `agenticAI_Day3.ipynb` · `test.csv` · `README.md`
- **`DAY4/`** — `agenticAI_Day4.ipynb` · `README.md`
- **`DAY5/`** — `agenticAI_Day5.ipynb` · `README.md`
- **`DAY6/`** — `agenticAI_Day6.ipynb` · `README.md`
- **`DAY7/`** — `tools.py` · `graph.py` · `app.py` · `requirements.txt` · `README.md`
- **`DAY8/`** — `tools.py` · `agents.py` · `team.py` · `app.py` · `requirements.txt` · `README.md`
- **`DAY9/`** — `bot.py` · `tools.py` · `agents.py` · `team.py` · `requirements.txt` · `README.md`
- **`BONUS_RAG/`** — `RAG-2.ipynb` · `RAG_Working.html` · `README.md`
- **`BONUS_LANGGRAPH_TOOLS/`** — `Langgraph_Chatbot_With_Tools.ipynb` · `README.md`

---

✨ *Crafted & maintained by **<your-name>** · 24B11EC169.*
