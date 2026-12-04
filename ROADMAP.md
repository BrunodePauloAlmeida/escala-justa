# Roadmap

## Where this is going

A roster tool a small business could use every week: legal by construction, fair, quick to replan, and able to explain itself.

## Constraints

- The workspace desktop has no internet; teams, demand and requests are generated.
- Every rule is data, with its legal source noted; the checker is independent of the solver.
- No machine learning; not legal advice.

## Phases

### 1. Rules and checker
- [ ] Rule language: limits, rests, Sunday rotation, breaks, regimes, skills, availability
- [ ] Built-in CLT rule set with sources
- [ ] Independent checker; generator of teams, demand and requests

### 2. The optimal roster
- [ ] Constraint model: coverage by hour and skill, rules, preferences
- [ ] Fairness: nights, weekends, Sundays, holidays; lexicographic objectives
- [ ] Exact on small teams; large-neighbourhood search with bounds on large ones

### 3. Replanning
- [ ] Absences, swaps, new demand; fewest changes; proof of minimum on small cases

### 4. Explanations
- [ ] Minimal conflicting sets of rules and requests; plain-language messages

### 5. The product
- [ ] Manager app: demand, rules, roster, swaps; employee view
- [ ] Export to spreadsheet and print

## Done means

- Zero violations from the independent checker on 10,000 generated rosters.
- Within 3% of the exact optimum on 300 small teams.
- A month for 50 employees with 6 skills planned in under 60 seconds.
- Replanning changes no more assignments than the proven minimum on 300 small cases, and runs in under 5 seconds on a 50-person month.
- Every explanation is minimal (removing any item makes the roster feasible) on 1,000 impossible cases.
- Same seed, same roster.

## Open decisions

- Which regimes are built in first (for example 6x1, 5x2, 12x36).
- How fairness is measured (worst person, spread, or both).
- How much a manager can override, and how the app records it.

## Later

- Holidays by city and state loaded from a file.
- Time-clock import to compare the roster with what was worked.
