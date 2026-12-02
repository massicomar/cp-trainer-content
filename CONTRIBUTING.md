# Contributing problems and drills

Each problem is one JSON file: `problems/<intended subject>/<id>.json`. Start from `templates/problem.template.json`, or copy an existing problem in the same subject. Run `npm run validate` before opening a pull request; CI runs the same check.

## Workflow for a new or draft problem

1. **Pick an id**: `<source>-<code>` in lowercase, e.g. `cses-1158`, `cf-166b`, `atcoder-dp-e`. Ids are permanent: never rename or reuse one.
   - **Set `author`** to your GitHub username.
   - **Set `collection`** to `"community"`. Maintainers can promote a problem to `"official"` after review. Players choose whether community problems appear in their sessions.
   - **Shortcut:** the app's **Contribute** page (`/contribute`) has a form that writes the whole file for you, with dropdowns for subjects and techniques and the same checks CI runs. Paste the problem's link under **From a link** and the id, judge, link and `license` are filled in. For CSES and Kattis the statement, title, constraints and difficulty are too; for AtCoder only the title and constraints, since its statements can't be copied.
2. **Read the original statement** on the judge, and check in **Sources** below what you may do with it.
3. **Fill `summary` and `license`.** Where the source allows it (CSES, Codeforces, Kattis per problem), copy the statement exactly as the judge shows it. Where it doesn't (AtCoder, SPOJ), write it in our own words. **From a link** on `/contribute` copies it for CSES and Kattis; Codeforces blocks automatic fetching, so paste those by hand (maintainers can also run `node ace content:fetch-statements` in the app repo, see its README). Leave out the title, the samples and the limits section; the limits go in `constraints`. Keep the judge's LaTeX (`$N$`, `\leq`) as it is rather than the rendered symbols. The validator warns if the statement contains technique words like "DP" or "segment tree", since that gives the answer away.
4. **Copy the limits into `constraints.text`.** The limits are the main clue, so be exact. Set `verified: true` once you've checked them on the judge page.
5. **Fill `answers`**: exactly one `intended` subject and one `intended` technique inside it. Add any other correct approach as `accepted`, and approaches that work but are heavier than needed as `overkill`.
6. **Add `distractors`**: the techniques someone would plausibly but wrongly pick. These become the wrong options.
7. **Write `explanation`, `traps` and `pairWith`.** `pairWith` lists problems with the same story but different constraints.
8. Add the layers for the subject (`/contribute` has a button for each, with the standard prompt):
   - **DP:** `dp-state` and `dp-transition`.
   - **Binary search on a value** (on the answer, on reals, k-th by counting, parallel): `bs-check`, `bs-lo` and `bs-hi`. Not for searching a sorted array.
   - **Segment trees and BITs:** `node-stores`, plus `lazy-tag` when the intended solution uses lazy propagation. Not for prefix sums, sparse tables or Mo's algorithm, which have no nodes.
9. Set `status` to `"ready"` when it's done. Drafts never appear in the app.

To retire a problem, set `"deprecated": true`. CI fails if a file that exists on `main` is deleted.

## Sources

The content repo is public, and the app shows every statement, so we only copy a statement where its site's license or terms allow it. Elsewhere we write it in our own words. CI checks each problem against the sources table (`SOURCES` in `scripts/validate.ts`): the `source`, the host of the `url`, and the `license`. The app shows a credit line under every statement, built from `source` and `license`.

| Source | `url` host | Statement | `license` |
|---|---|---|---|
| CSES | `cses.fi` | Copy it exactly (CC BY-NC-SA 4.0) | `{ "id": "cc-by-nc-sa-4.0" }` |
| Codeforces | `codeforces.com` | Copy it exactly (its [materials license](https://codeforces.com/blog/entry/967)) | `{ "id": "codeforces" }` |
| Kattis | `open.kattis.com` | Per problem: open the problem's **Metadata** tab and look at **Source & License**. If it's CC BY-SA 3.0, copy it exactly; otherwise use our own words | `{ "id": "cc-by-sa-3.0", "author": "…", "contest": "…" }`, with the author and the source from that box, e.g. `"author": "Daniel Espling", "contest": "NCPC 2013"` |
| AtCoder | `atcoder.jp` | **Our own words only**: its terms keep all rights in its texts | `{ "id": "own-words" }` |
| SPOJ | `www.spoj.com` | **Our own words only**: "All Rights Reserved" | `{ "id": "own-words" }` |

- **When in doubt, our own words.** `own-words` is allowed for every source.
- **Our own words** means the same task written from scratch: new sentences, your own small example, and nothing copied or translated from the original, its samples included. Keep the variable names when they help ($N$, $h_i$), the `Input` and `Output` sections, the `title` and the `url`, so players can still submit on the judge. Don't name the technique.
- **Spanish:** `es.summary` translates `summary` and keeps its license. For a CC BY-SA statement (Kattis), the translation is CC BY-SA too.
- **Not allowed** (CI rejects these hosts):
  - LeetCode: its terms call every question its "sole and exclusive property".
  - USACO: usaco.org states no license.
  - Sites nobody has checked yet: Timus, oj.uz, Luogu, Szkopuł, Library Checker, NOI.
- **Not added yet:** IOI (CC BY in the years checked), JOI (CC BY-SA 4.0 in the years checked) and Project Euler (CC BY-NC-SA 4.0, problems 1–100 only, since its rules ask people not to publish solutions past 100). Before the first problem from one of them, check that year's license and add the source to `SOURCES` (and to its copy in the app, `app/services/content_rules.ts`).
- Adding any other site works the same way: read its terms, then add a row to `SOURCES` in the same pull request, with a link to what you read.

What each source allows, with links to its terms, is in `THIRD-PARTY-NOTICES.md`. This is our reading of those terms, not legal advice.

## Fields

| Field | Required | Notes |
|---|---|---|
| `schemaVersion` | yes | Always `1` for now |
| `id` | yes | Must match the file name |
| `status` | yes | `draft` or `ready`. A `ready` problem needs a summary (≥ 20 characters) |
| `author` | yes | Your GitHub username; shown as "Added by @author" |
| `collection` | yes | `community` for new problems; maintainers promote them to `official` |
| `title` | yes | Original title; the app hides it until the problem is finished |
| `source`, `url` | yes | `source` is one of the judges in **Sources**; the URL host must be one of its hosts |
| `license` | yes | What the statement is under; see **Sources**. `{ "id": "own-words" }` when we wrote it |
| `difficulty.tier` | yes | `easy` / `medium` / `hard`: what sessions filter on |
| `difficulty.scale`, `.value` | yes | The original rating: `cf` + `"1700"`, `usaco` + `"E"`, `kattis` + `"3.6"`, or `estimate` + `"M"` when the judge has no rating |
| `summary` | yes | The statement: copied exactly where the source allows it, our own words elsewhere (see **Sources**). May be `""` while the problem is a draft |
| `constraints.text`, `.verified` | yes | |
| `answers.subjects` | yes | `[{ "id": "dp", "role": "intended" }, …]` |
| `answers.techniques` | yes | Technique ids from `taxonomy.json`. Each one must belong to a subject listed in `answers.subjects` |
| `appearsIn` | no | Extra sessions to show the problem in. Distractors in `problems/other/` use this |
| `distractors` | no | Technique ids to prefer as wrong options. They can't also be correct answers |
| `explanation` | yes | Shown after the technique layer |
| `traps` | no | Shown in the problem recap |
| `pairWith` | no | Must reference existing ids |
| `extraLayers` | no | Layers 3+ (see below) |
| `notes` | no | For authors only |
| `deprecated` | yes | `false` unless the problem is retired |
| `es` | no | Spanish versions of the texts (see below). Keep it as the last key |

## How the app turns a file into questions

- **Layer 1, subject.** The options are the six subjects plus "None of these". It's only asked when the session includes more than one subject.
- **Layer 2, technique.** Up to four options: the intended technique plus three wrong ones, shuffled.
  - The wrong ones come from your `distractors` first (any subject is fine), then the intended technique's `confusableWith`, then other techniques of the same subject.
  - Greedy and ad hoc can show up as a wrong option on any problem, about a third of the time, because brute force or a greedy idea looks plausible whenever the limits are small.
  - Each `overkill` technique takes one of the wrong-option slots about half the time.
  - `accepted` and `overkill` techniques are never marked wrong.
  - If the player picks an `accepted` subject in layer 1 and the file lists a technique for that subject, layer 2 asks about that subject instead.
- **Layers 3+** come from `extraLayers`. They're asked when the session includes the problem's intended subject; a session that only reached the problem through an `accepted` subject skips them. Each layer has:
  - `key`: unique within the file, e.g. `dp-state`. `subject` and `technique` are reserved for layers 1 and 2.
  - `kind`: one of `dp-state`, `dp-transition`, `bs-check`, `bs-bounds`, `node-stores`, `lazy-tag`, `complexity`, `observation`, `trap`, `custom`. The `bs-lo` and `bs-hi` layers both have kind `bs-bounds`.
  - `prompt`: the question shown to the player.
  - `options`: 2–6 entries, each with an `id` (a single letter), a `text`, and an optional `why`. The player sees `why` when they pick that option, so write it for the wrong options.
  - `accepted`: the ids of the correct options.
  - `explanation`: shown after the player answers.

## Writing good DP layers

- **State options.** The wrong states should be ones people actually try:
  - a state that **loses information** (`dp[i]` when the last choice matters);
  - one that is **too big** (`dp[mask]` with n = 1000, a table over 1e9 values);
  - one with the **wrong objective** (counting instead of minimizing);
  - **the state from the paired problem** (Knapsack 1's state on Knapsack 2).
- **Transition options.** Use real bugs:
  - wrong loop order (permutations vs combinations);
  - reusing an item;
  - a greedy shortcut;
  - a correct but too-slow recurrence (say so in its `why`).
- When two states are both correct (for example `dp[i][t]` vs `dp[i][j]` in Sleeping Schedule), list both in `accepted`.

## Writing good binary search layers

Three layers, with the standard prompts from `/contribute`:

| Key | Kind | Prompt |
|---|---|---|
| `bs-check` | `bs-check` | You binary search the answer. Which technique checks one candidate value? |
| `bs-lo` | `bs-bounds` | What's lo (L), the low end of the range where the answer can be? |
| `bs-hi` | `bs-bounds` | What's hi (R), the high end of the range where the answer can be? |

- **The check.** The right option names the technique and what it computes ("Greedy: cut whenever the sum would go over S; check ≤ k parts"). Wrong options:
  - a check that's **right but too slow** (BFS per query, a heap popped k times, simulating 1e9 steps); say so in its `why`;
  - **a near miss**: the right check with one detail wrong (no cap at m in a row count, only raising the median element);
  - a check that **answers a different question** (a sum where the problem asks for a maximum).
- **lo and hi.** Bounds are about the range where the answer can be, so:
  - **Accept every valid bound** among the options. A loose but safe one ("1e18", "1") is right; its `why` says it's valid but loose.
  - A wrong bound **excludes the answer** (give a small counterexample in its `why`), **overflows** ("n·m in a 32-bit int"), or **breaks the check's domain** (a speed of 0, a greedy that assumes no element is bigger than S).
  - Don't offer options that differ only by ±1 (0 vs 1, n vs n + 1): which one is right depends on how the loop is written, not on the problem.
  - Say in the explanation why the right bound holds, and what to print when check(hi) fails (−1).

## Writing good segment tree layers

`node-stores` asks "What should each node store?"; `lazy-tag` asks "What's the lazy tag, the pending update a node keeps for its children?".

- **node-stores.** The right option is what a node keeps, in words ("the sum and the maximum of its range"). For a BIT, describe its block. Good wrong options:
  - something that **can't be merged** from two children ("the number of distinct letters": "ab" + "bc");
  - something that **misses what an operation needs** (a sum without the max, so a range mod can't skip nodes);
  - something **too big** (a bitset over 1e9 values, a count per value in every node);
  - something that **depends on the query** (the k-th smallest, "how many are greater than k").
  When a different structure also works (26 counters instead of a mask, a merge sort tree instead of a persistent tree), accept it and say why in its `why`.
- **lazy-tag.** The question is how pending updates **compose**. The right option says what a new update does to a pending tag ("a new assign clears the pending add"). Good wrong options: the wrong kind of tag (add for an assignment), a tag that loses information (only a flip flag when sets exist), the right tags applied in the wrong order, and no tag at all (O(n) per update).

## Spanish (`es`)

Players with the UI in Spanish see Spanish texts where they exist and the English ones otherwise, field by field. Usually only the texts that explain are translated. A problem used in a lesson's `apply` step also translates its statement (`summary`) and each layer's `prompt` and `options`; CI requires them once that lesson is `ready`. `constraints` and technique names stay in English.

```json
"es": {
  "summary": "…",
  "explanation": "…",
  "traps": ["…", ""],
  "layers": { "dp-state": { "prompt": "…", "options": { "a": "…", "b": "…" }, "explanation": "…", "why": { "b": "…" } } }
}
```

- `summary` translates the statement: same sections (Entrada, Salida), same LaTeX, the input-format block as it is. Don't name the technique in it either: the validator warns about words like "mochila" or "programación dinámica".

- `traps` has one entry per English trap, in the same order. An empty string means "use the English one".
- `layers` is keyed by the extra layer's `key`, and `options` and `why` by option id. CI checks that they exist.
- Write in neutral Latin American Spanish with *tú*, like the app's UI ("prueba", "fíjate"). Keep the usual CP terms in English where Spanish-speaking competitors do (DP, greedy, bitmask, BFS, segment tree…), and leave math and problem names as they are.
- `/contribute` has a Spanish box next to the statement, each explanation, trap, layer prompt, option and "why".

## Drills

Drills are the short "quick questions" between problems. They live in `drills/`:

- **`drills/big-o.json`**: the time table. The app generates three kinds of drills from it: the largest complexity that fits a bound, up to which n a complexity fits, and whether a (complexity, n) pair fits. Every generated case is clear: the table's verdict and the arithmetic (against `opsPerSecond`) must agree with a 2× margin, so nothing hinges on 1.2·10⁸ operations. The explanations show that arithmetic. You'd only edit this file to tune a `maxN` threshold or the `nValues` drills ask about; `maxN` must not grow along the list, which goes from the slowest-growing complexity to the fastest.
- **`drills/<subject>.json`**: algorithms of one subject with their time complexity. Lessons that include the subject ask "What's the time complexity of …?" with the right complexity and the three wrong ones, shuffled.

```json
{
  "id": "dijkstra-heap",
  "name": "Dijkstra with a binary heap",
  "complexity": "O((n + m) \\log n)",
  "wrong": ["O(n \\cdot m)", "O(n + m)", "O(n^2 \\log n)"],
  "explanation": "Each edge can push one heap entry, and each heap operation costs O(log n).",
  "es": { "explanation": "Cada arista puede agregar una entrada al heap, y cada operación del heap cuesta O(log n)." }
}
```

- **`name`** is English and specific enough to have one complexity: "Dijkstra with a binary heap", not "Dijkstra"; say what n, m, q are when it isn't obvious.
- **`complexity` and `wrong`** are LaTeX without `$`. Wrong options should be mistakes people make: the naive version's complexity, a missing log factor, a related algorithm's bound (say which in the explanation). Never a bound that is also true for the named algorithm.
- **`id`** is unique within the file. Removing an algorithm retires it in the app; nothing breaks.
- CI checks the schema, unique ids, that the subject exists and isn't hidden, and that no wrong option equals the right one.

## Lessons (Lecciones)

Lessons teach one technique at a time. The app plays them at `/aprender/<subject>`; drafts only when it runs with `CONTENT_INCLUDE_DRAFTS=true`, so you can play yours while you write it.

- **`courses/<subject>.json`** orders a subject's lessons into sections (`basico`, later `intermedio`, `avanzado`). The order is a suggestion: nothing is ever locked. Every unit is in exactly one course.
- **`units/<subject>/<name>.json`** is one lesson, with id `<subject>.<name>` (usually its technique id, e.g. `dp.coin-change`). It's a list of cards: short blocks of an `idea`, maybe a `diagram`, then the 1–3 checks (`question`, `slots`, `drill`) that use it; then `signals` and one question about them, `apply`, `recap`. 3–5 checks in all. A lesson takes 5–12 minutes; a line's first lesson may run to about 15.

```json
{ "type": "question", "key": "coins-outside",
  "prompt": "With `for c in [2, 3]: …`, what is `dp[5]`?",
  "options": [{ "id": "a", "text": "1" }, { "id": "b", "text": "2", "why": "…" }],
  "accepted": ["a"], "explanation": "…",
  "es": { "prompt": "…", "options": { "b": "…" }, "why": { "b": "…" }, "explanation": "…" } }
```

- **Card `key`s are permanent,** like problem ids: attempts refer to them. Every card has one.
- **Teach, then check.** A check never comes before the card that teaches what it needs: if a question relies on an idea (a memo, a start value, a new recurrence), a card before it says it. Teach the principle and let the question apply it, rather than giving the answer away. A diagram comes after the state and transition are explained; when a question brings in a new recurrence, a diagram after it can show it step by step.
- **A line's first lesson starts with the vocabulary:** state, transition, base cases and where the answer is, with no problem yet. Its first example comes after ("Let's look at an example"). The other lessons can start from a problem.
- **Questions make you use the idea, not repeat it.** Trace a small case, pick the state or the loop, spot a classic bug, recognize the idea in a different story, say the complexity. Not "what did the card say?". Every wrong option gets a `why`.
- **Wrong options are near misses:** the right shape with one detail wrong. An offset off by one, the loop in the wrong direction, a wrong base case, min for max, the last move instead of the first, the same story with one rule changed. Keep the right option about as long as the others: if it's usually the longest, players learn to pick the longest. Shorten the right one rather than padding the wrong ones. Reviewers check this; CI doesn't.
- **`slots`** sorts chips into labeled slots: you place each chip, then check. Each slot takes exactly one chip; a chip with `"slot": null` is a fakeout that belongs nowhere. Every chip has a `why`, shown when it's put in the wrong place. Use it to tell parts apart (state, transition, base case), with a near miss as the fakeout:

```json
{ "type": "slots", "key": "parts", "prompt": "Put each piece where it belongs; one belongs nowhere.",
  "slots": [{ "id": "state", "label": "State" }, { "id": "transition", "label": "Transition" }, { "id": "base", "label": "Base case" }],
  "chips": [{ "id": "a", "text": "`dp[i]` = …", "slot": "state", "why": "…" },
            { "id": "b", "text": "`dp[i] = dp[i−1] + dp[i−3]`", "slot": "transition", "why": "…" },
            { "id": "c", "text": "`dp[0] = 1`", "slot": "base", "why": "…" },
            { "id": "d", "text": "`dp[n]`, read at the end", "slot": null, "why": "…" }],
  "explanation": "…",
  "es": { "prompt": "…", "slots": { "state": "Estado", "transition": "Transición", "base": "Caso base" },
          "chips": { "a": "…" }, "why": { "a": "…" }, "explanation": "…" } }
```

- **`drill`** asks one algorithm from `drills/<subject>.json`, as `"algorithm": "dp:coin-combinations"`.
- **`apply`** lists 1–2 bank problems whose intended technique is the lesson's. They're played without the subject question, so the extra layers are what's left to ask. The technique question offers only the techniques learned on the line, and it's skipped when that leaves one. A Spanish lesson shows the problem in Spanish, so before a lesson is `ready` its apply problems need the full `es` block (see Spanish below).
- **`diagram`** cards give the input and the app computes the steps: `dp-1d` (a recurrence over offsets, ≤ 12 cells, with an optional `cellCost` per cell, e.g. the price of each step), `dp-2d` (`paths`, `lcs`, `knapsack`, ≤ 6 × 6), or hand-written `frames` (≤ 3 rows × 12 cells) for what the generators don't cover. `schema/unit.schema.json` has the exact fields. Use your own inputs, not the apply problems' samples.
- **Texts** take a small Markdown subset (paragraphs, **bold**, *italic*, `` `code` ``, lists, code blocks) and `$…$` for KaTeX. Options are one line.
- **Spanish:** unlike problems, lessons are our own writing, so `es` translates everything: the card texts, prompts and options too. Same style as the problem `es` blocks.
- CI checks the schemas, that every unit is in one course, unique card keys, real options in `accepted` and `es`, real slots and one chip per slot in `slots` cards, that drills and problems exist, that apply problems match the technique (and are ready and in Spanish if the unit is), and that diagram data fits its size (a `cellCost` has one number per cell).

## Taxonomy

`taxonomy.json` defines subjects and techniques. Technique ids are `<subject>.<slug>` and are permanent, like problem ids. The `other` subject is hidden: it holds greedy and ad hoc answers for distractor problems and is never a session choice.
