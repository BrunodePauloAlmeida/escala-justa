# Research notes

Facts checked on 4 December 2026. This is background for configurable rules, not legal advice.

## Brazilian working-time rules (CLT and related law)

- Art. 66 CLT: between two working days there must be a rest of at least 11 consecutive hours.
- Art. 67 CLT: every employee is entitled to a weekly rest of 24 consecutive hours, which should coincide with Sunday, wholly or in part, except for public convenience or imperative need of the service.
- When the 11-hour rest comes right before the weekly rest, the two add up: 35 consecutive hours. Tribunal Superior do Trabalho Súmula 110 treats hours worked into that period as overtime.
- Art. 71 CLT sets the break within a shift; for shifts of up to 6 hours (over 4) it is 15 minutes.
- Commerce: Lei 10.101/2000, art. 6, sole paragraph (wording of Lei 11.603/2007), says the weekly paid rest must coincide with Sunday at least once in every period of at most three weeks.
- There is case law on art. 386 CLT, which gives women a Sunday rest every two weeks, and how it interacts with the commerce rule; this is a configurable rule, not a fixed one.

## The roster problem

- Nurse rostering (personnel rostering) assigns people to shifts under hard and soft constraints and is NP-hard.
- Benchmarks: the International Nurse Rostering Competitions INRC-I (2010) and INRC-II (a multi-stage version).

## Solver

- OR-Tools is open source from Google under the Apache 2.0 License and is installed with pip. Its CP-SAT solver has won many gold medals in the MiniZinc Challenge.
