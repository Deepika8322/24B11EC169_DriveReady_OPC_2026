# 👥 Day 08 — An AI Workforce with a Supervisor

**Domain:** Sweet Crumbs Home Bakery · **Level 3 — Multi-agent sign-off** · **Runs in VS Code**
**Files:** [`tools.py`](tools.py) · [`agents.py`](agents.py) · [`team.py`](team.py) · [`app.py`](app.py) · [`requirements.txt`](requirements.txt)

## Concepts
| Topic | One-line takeaway |
|---|---|
| Design from the owner's problems | List where the owner loses time or money, group the problems, and each group becomes a role. |
| Role cards | Job · tools · reads · writes · needs approval · never. Write the card before the code. |
| Shared-state contract | Every key in the state has one writer and known readers. |
| Project structure | `tools.py → agents.py → team.py → app.py`, one file per job. |
| Supervisor pattern | A manager node decides who works next; every worker reports back to it. |
| Deciding | Code rules first, model judgement for the rest. |
| Recursion limit | A safety stop (`recursion_limit`, `GraphRecursionError`) so a loop cannot run forever. |
| Logging | Every step and the supervisor's reason go to `team.log`. |

## The three roles
| Role | Job | Tools | Approval |
|---|---|---|---|
| **Marketing** | Draft Instagram posts and offers for the owner | none (writing only) | Owner reviews before posting |
| **Sales & Support** | Answer customers and collect complete orders | `get_price`, `is_open`, `search_faq` | Only for discounts |
| **Operations** | Save approved orders and write the invoice | `save_order` | Owner approves before saving |

## What I built
```
START → supervisor ──┬─ sales ───────────────┐
        ▲            ├─ marketing ───────────┤
        │            ├─ operations → owner_approval ─┬─ yes → operations ─┐
        └────────────┴─ FINISH → END                 └─ no  → decline ────┘
        (every worker reports back to the supervisor)
```
- **`TeamState`** has `message`, `reply`, `order` (Sales writes), `approved` (owner approval writes), `invoice`, `post`, `done` and `next`.
- **`sales`** is a `create_agent` with three tools plus a structured `OrderCheck` that marks an order complete only when name, item, quantity and date are all present.
- **`supervisor`** uses code rules first (order handled, post drafted, customer answered), and asks the model only when the answer is not obvious.
- **`operations` always goes through `owner_approval`**, and each worker acts at most once per request.
- **`app.py`** runs the team in the terminal with `recursion_limit: 15` and a polite fallback.

## Multi-agent sign-off tests
1. `Do you deliver?` → sales answers, no approval is asked.
2. `I'm Ravi, 2 eggless plum cakes for 24 Dec` → sales → owner approval → **yes** → operations → invoice, and a row in `data/orders.csv`.
3. Same order, answer **no** → decline, and the file does not change.
4. `Owner: write a Diwali post for our plum cakes` → marketing → a draft post.
5. Open `team.log` to see every step and the supervisor's reasons.

## Break it on purpose
Remove the supervisor's code rules and set `recursion_limit` to 6. Run an order and see what happens, then read `team.log`.

## Run it
```bash
pip install -r requirements.txt
cp .env.example .env               # add GROQ_API_KEY
python app.py
```

## Takeaways
- Three clear roles beat five vague ones.
- One writer per important key avoids two agents overwriting the same order.
- Logs record decisions and reasons, never secrets such as API keys.
