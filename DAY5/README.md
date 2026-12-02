# 🧠 Day 05 — Memory & RAG

**Domain:** Sweet Crumbs Single Agent · **Notebook:** [`agenticAI_Day5.ipynb`](agenticAI_Day5.ipynb)

## Concepts
- **Three kinds of memory:** conversation memory, stored knowledge, and saved records.
- **Checkpointer + `thread_id`:** each customer gets an isolated conversation.
- **Embeddings:** meaning turned into numbers so similar sentences sit close together.
- **Vector database (ChromaDB):** find facts by meaning, not exact words.
- **RAG:** retrieve first, then answer only from what was retrieved.

## What I built
1. A ChromaDB collection, `sweet_crumbs_faq`, with **12 policy facts** (delivery, payment, cancellation, photo cakes, notice, eggless, allergens, storage, message, candles, discounts, pickup).
   - Searching "Can you send the cake to my house?" finds the delivery fact even though the word "deliver" is missing.
2. A `search_faq(question)` tool that returns the top 3 matching facts.
3. The complete agent:
   ```python
   agent = create_agent(model=llm,
                        tools=[get_price, is_open, log_order, search_faq],
                        system_prompt=SYSTEM,
                        checkpointer=InMemorySaver())
   ```
4. A `chat(thread_id, text)` helper. Ravi and Sravani chat on separate threads without mixing up details, and Ravi's thread remembers his name while also using RAG for delivery rules.

## Takeaways
- Use prompts for behaviour, tools for live data, RAG for large or changing knowledge.
- "If it isn't in the retrieved facts, say *I'll check with the owner*" prevents made-up policies.
- `InMemorySaver` is lost when the session ends; use a database checkpointer for production.
