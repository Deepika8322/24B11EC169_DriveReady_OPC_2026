# 📦 Day 02 — Prompts, Memory & the Python Agents Need

**Domain:** Sweet Crumbs Home Bakery Chatbot · **Notebook:** [`agenticAI_Day2.ipynb`](agenticAI_Day2.ipynb)

## Concepts
- **Messages and roles:** `system`, `user`, `assistant`.
- **4-Pillar system prompt:** `ROLE`, `FACTS`, `RULES`, `FORMAT`.
- **Few-shot examples:** show the model what a good answer looks like.
- **JSON output:** answers that code can parse.
- **Memory by hand:** keep a `history` list and resend it on every call.

## What I built
1. Called Groq through the **OpenAI SDK** by only changing `base_url` to `https://api.groq.com/openai/v1`.
2. Wrote a 4-pillar prompt that embeds the menu (plum cake Rs 500, chocolate cake Rs 650, cupcake Rs 80) and says "I'll check with the owner" when unsure.
3. Practised the Python agents rely on:
   - `dict` lookups: `MENU["donut"]` crashes, `MENU.get("donut", "not on menu")` does not.
   - `json.dumps` / `json.loads` to move an order between code and text.
   - Type hints and docstrings, e.g. `get_price(item: str, qty: int = 1)`.
   - `try / except` so a missing variable or API problem fails politely.
4. Built a chat loop with `history`, a polite fallback for `RateLimitError` / `APIConnectionError`, and `functools` helpers.

## Takeaways
- The model is stateless, so *you* are the memory.
- A clear prompt structure beats a long vague one.
- Catching errors turns a crash into a friendly message.
