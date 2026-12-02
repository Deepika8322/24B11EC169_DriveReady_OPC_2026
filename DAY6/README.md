# 🔀 Day 06 — Workflows, Planning & LangGraph

**Domain:** Sweet Crumbs Multi-Path Router · **Notebook:** [`agenticAI_Day6.ipynb`](agenticAI_Day6.ipynb)

## Concepts
- **Workflow vs. agent:** a workflow follows paths you design; an agent chooses its own steps.
- **State:** one shared object that travels through the graph.
- **Nodes and edges:** nodes do work, edges say what comes next.
- **Conditional edges:** a function picks the next node from the state.

## What I built
```
START → classify ──┬─ order → take_order (order_agent) ─┐
                   ├─ faq   → answer_faq (faq_agent) ───┼→ END
                   └─ other → friendly greeting ────────┘
```
1. `BakeryState` (`TypedDict`) with `message`, `intent`, `reply`.
2. `Intent` (Pydantic) with values `order`, `faq`, `other`, used through `llm.with_structured_output(Intent)`.
3. Two focused agents:
   - **`faq_agent`:** price, timing and policy questions (`get_price`, `is_open`, `search_faq`).
   - **`order_agent`:** takes and saves orders (`get_price`, `log_order`).
4. A no-LLM `other` node that replies with a fixed greeting.
5. `route(state)` returns the intent, and `add_conditional_edges` sends the message to the right node.
6. `graph.get_graph().draw_mermaid_png()` to see the graph and `graph.stream(..., stream_mode="updates")` to watch each step.

## Test messages
- "Do you deliver to my area?" → `faq`
- "I'm Ravi, book 2 eggless plum cakes for 24 Dec" → `order`
- "Good morning!" → `other`
- "Is the plum cake nut-free?" → `faq`

## Takeaways
- Small, focused agents are easier to test and safer than one agent with every tool.
- Simple replies like greetings should not cost an LLM call.
- Next steps: a complaints branch and a review step for large orders.
