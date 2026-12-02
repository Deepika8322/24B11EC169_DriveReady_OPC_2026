# 🛠️ Day 04 — Tools, Structured Output & Google Sheets

**Domain:** Sweet Crumbs Autonomous Ordering · **Notebook:** [`agenticAI_Day4.ipynb`](agenticAI_Day4.ipynb)

## Concepts
- **Function calling:** the model asks for a tool; your code runs it and returns the result.
- **`@tool`:** the docstring is the manual the model reads to pick the tool.
- **Pydantic schemas:** validate that data is complete and correctly typed.
- **Rate limits:** `max_retries=3` plus a polite fallback message.

## What I built
| Piece | What it does |
|---|---|
| `Order` (Pydantic) | `name`, `item` (`Literal` of 3 menu items), `qty` (`>= 1`), `date`, `eggless`. |
| `get_price(item, qty)` | Looks up the menu and returns the total in rupees. |
| `is_open(day)` | Returns opening hours for a day of the week. |
| `log_order(...)` | Validates with `Order`, then appends a row to the **Sweet Crumbs Orders** Google Sheet via `gspread`. |
| `create_agent(...)` | Wires the model, the three tools and the system prompt together. |

The `chat()` function keeps the full message list as `history` and returns a friendly fallback if the agent throws an error.

## Sample conversation
1. *"Are you open on Sunday? How much are 2 chocolate cakes?"* → Sunday 10 am to 6 pm, Rs 1300.
2. *"I'm Ravi. Please book 2 eggless chocolate cakes for 24 Dec."* → order saved, read back with the Rs 1300 total.

## Takeaways
- Prices and hours come from tools, never from the model's memory.
- Validation inside `log_order` stops bad data reaching the sheet.
- Printing the messages (`m.pretty_print()`) shows the trace: human message, tool request, tool result, final answer.

## Setup
Needs `GROQ_API_KEY` in Colab Secrets and a Google sign-in (`auth.authenticate_user()`). The first cell creates the sheet; on later runs use `gc.open("Sweet Crumbs Orders")` instead of `gc.create(...)`.
