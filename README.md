# Escala Justa

**Staff rosters for small businesses such as restaurants, clinics and shops, that follow Brazilian working-time rules, cover demand hour by hour, and share nights, weekends and Sundays fairly. When someone calls in sick or two people swap, it replans with as few changes as possible, and when a roster is impossible it explains exactly which rules collide.**

Most small businesses in Brazil still build the staff roster in a spreadsheet, and it is easy to break a rule without noticing: fewer than 11 hours between two shifts, no 24-hour weekly rest, too many Sundays in a row. The roster problem itself is NP-hard. Escala Justa turns the rules into checkable code, solves the roster optimally where it can, and stays useful day to day when plans change.

## The hard problem

1. **Rules as code.** A rules engine for working time: daily and weekly limits, 11 hours between shifts, the 24-hour weekly rest, Sunday rotation, breaks within a shift, special regimes such as 12x36, plus company rules, skills, availability and contracts. Rules are versioned and configurable, never hard-coded.
2. **The optimal roster.** Coverage of demand by hour and skill, with fairness across people (nights, weekends, Sundays, holidays) and preferences, solved as a constraint program with lexicographic objectives: exact on small teams, large-neighbourhood search with bounds on large ones.
3. **Minimal-change replanning.** Absences, swaps and new demand are absorbed by changing as few assignments as possible, and the solver proves the minimum on small cases.
4. **Explanations.** When no roster exists, a minimal set of conflicting rules and requests is extracted and shown in plain words ("Ana cannot close on Saturday and open on Sunday because of the 11-hour rest").
5. **An independent checker.** Separate code that reads only the roster and the rules and lists every violation.
6. **The product.** A web app for the manager (demand, rules, roster, swaps) and a simple view for each employee.

## How it is checked

- The checker shares no code with the solver and must find zero violations in every roster.
- Exact solutions on small teams are the reference for the large-team search.
- Every explanation is verified to be minimal: removing any one item makes the roster possible.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Rules this project follows

- Not legal advice. The built-in rule set follows the CLT as documented in docs/research.md, and every rule can be changed by the user or by a collective agreement.
- No machine learning: constraint programming and search.
- Teams and demand are generated; no real employee data.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12 with OR-Tools (CP-SAT), FastAPI and a TypeScript web app.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
