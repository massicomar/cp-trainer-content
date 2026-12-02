# cp-trainer-content

The problem bank for CP Trainer, a Duolingo-style app for practicing *recognizing* which algorithm solves a competitive programming problem.

```
taxonomy.json                  subjects → techniques
problems/<subject>/<id>.json   one file per problem
drills/big-o.json              the time table quick questions are generated from
drills/<subject>.json          algorithms of a subject with their complexity
courses/<subject>.json         the order of a subject's lessons, in sections
units/<subject>/<name>.json    one lesson (Lecciones): idea, questions, signals, apply, recap
schema/                        JSON Schemas (the contract with the app)
templates/                     copy this to add a problem
scripts/validate.ts            CI checks (npm run validate), with the sources table
SELECTION.md                   overview of the starter set (contains answers!)
LICENSE                        CC BY-NC-SA 4.0, for our own content
THIRD-PARTY-NOTICES.md         the statements copied from judges, and their licenses
```

The bank has 165 problems: the starter set of 107, plus 58 that Module 2 added for Number Theory, Binary Search and Segment Tree (from `CANDIDATES.md`):

| Subject | Easy | Medium | Hard | Extra layers |
|---|---|---|---|---|
| Dynamic Programming | 10 | 10 | 10 | DP state + transition on every problem |
| Graphs, Geometry | 5 each | 5 each | 5 each | none |
| Number Theory | 12 | 17 | 14 | none |
| Binary Search / D&C | 11 | 9 | 9 | check + lo + hi on the problems that binary search a value (12) |
| Segment Tree | 9 | 9 | 13 | what each node stores on the tree problems (23), plus the lazy tag on lazy ones (4) |
| Distractors (greedy, shown in DP sessions) | 2 | – | – | none |

Every problem has its statement in `summary` and a Spanish `es` block with its explanations (drafts to review). The statement is copied from the judge where its license allows it (CSES, Codeforces, our Kattis problems) and written in our own words where it doesn't (AtCoder, SPOJ); the `license` field says which. Some still need their limits re-checked on the judge page (`constraints.verified: false`); see `CONTRIBUTING.md`.

`drills/` has the Big O table plus 58 algorithms across the six subjects (about 10 each).

`courses/dp.json` has the first section of lessons, DP básico: 6 units in `units/dp/`, all drafts to review. The app plays them at `/aprender/dp` when it runs with `CONTENT_INCLUDE_DRAFTS=true`.

```bash
npm ci
npm run validate          # errors fail; warnings are summarized
npm run validate:verbose  # list warnings too
```

**License:** our own content is [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (`LICENSE`): the explanations, questions, lessons, drills, and the statements we wrote ourselves. The statements copied from CSES, Codeforces and Kattis keep their own licenses, credited in `THIRD-PARTY-NOTICES.md` and next to each statement in the app. Which sources we can copy from, and how, is in `CONTRIBUTING.md` under **Sources**.
