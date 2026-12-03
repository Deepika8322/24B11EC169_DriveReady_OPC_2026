# 🧑‍⚖️ Day 07 — VS Code, Hand-offs & Owner Approval

**Domain:** Sweet Crumbs Home Bakery · **Level 3 — Multi-agent** · **Runs in VS Code, not Colab**
**Files:** [`tools.py`](tools.py) · [`graph.py`](graph.py) · [`app.py`](app.py) · [`requirements.txt`](requirements.txt) · [`.env.example`](.env.example) · [`.gitignore`](.gitignore)

## Concepts
| Topic | One-line takeaway |
|---|---|
| Colab → VS Code | A real project is a folder of `.py` files you run with `python app.py`. |
| Project, venv, secrets | `.venv` holds this project's libraries; the key lives in `.env`; `.gitignore` is written before the first commit. |
| Splitting an agent | Split when roles need different tools, rules or permissions, or a human sits in between. |
| Hand-off through the state | One node writes a checked key (the `Order`), the next node reads it. |
| Checkpoints | State is saved after every step, per `thread_id`, so a graph can pause and resume. |
| Human in the loop | Nothing is saved or confirmed until the owner says yes. |
| `interrupt()` and resume | The graph stops, asks the owner, and continues with `Command(resume=...)`. |

## What I built
Two roles with the owner's approval between them:

```
START → sales → owner_approval ──┬─ yes → operations → END
                                 └─ no  → decline    → END
```

- **`tools.py`**: `ChatGroq` model, `MENU`, and `save_order()` that appends to `data/orders.csv`.
- **`graph.py`**: Pydantic `Order`, `BakeryState`, and the four nodes. `sales` extracts and prices the order, `owner_approval` calls `interrupt()`, `operations` saves, and `decline` replies politely.
- **`app.py`**: a terminal loop with one `thread_id` per order. It shows the owner the order, reads `yes / no`, and resumes the graph.

## Test it like the owner
1. `I'm Ravi, 2 eggless plum cakes for 24 Dec` → answer **yes** → a row appears in `data/orders.csv`.
2. Send another order → answer **no** → the file does not change.
3. `3 donuts for Friday` → the Pydantic check stops it before the owner is asked.

## Break it on purpose
Move `save_order` above `interrupt()` in the approval node, approve once, and count the rows. Explain what happened, then move it back. (Hint: the node re-runs from the top when it resumes.)

## Run it
```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # then add GROQ_API_KEY
python app.py
```

## Takeaways
- A graph can stop and wait for a person, which is how approval rules become part of the system.
- Pydantic validation at the hand-off keeps bad data away from the owner and the file.
- Sales here is a plain extraction step, so a message with missing details falls into the error message. Day 8 turns it into a full agent.
