# Problem candidates: two per technique

> **Spoilers:** this file names the intended technique for every problem. It's for authors, not players.

Every technique in `taxonomy.json` gets **at least two problems** whose intended answer is that technique. The **In the bank** column lists what `problems/` already has. **New problem** fills the gap. Rows marked **added** are in `problems/` now: Module 2 added the 58 for Number Theory, Binary Search and Segment Tree (2026-12-02), and every Module 2 problem is ready except the SPOJ ones, still marked (draft) (D-151). The rest is the list to add from.

The picks start from the research bank (*Competitive programming problem bank.md*), keep only the sites allowed in [CONTRIBUTING.md › Sources](CONTRIBUTING.md#sources), and add problems where the old bank had none.

| | |
|---|---|
| Techniques | 105, all with ≥ 2 problems once these are added; 54 with at least one easy problem (40 before the easy round) |
| New problems | **140**. First round: 112 (Codeforces 53, CSES 38, SPOJ 12, Kattis 6, AtCoder 3). Easy round ³: 28 (CSES 11, Codeforces 10, Kattis 7) |
| Statement | 121 copied exactly (CSES, Codeforces, Kattis CC BY-SA). 2 more can be copied once `cc-by-3.0` is in `SOURCES` ². 17 in **our own words**: every SPOJ and AtCoder problem, plus 2 Kattis problems whose license isn't open |
| Tiers | 48 easy, 49 medium, 43 hard |

## How these were checked (2026-11-29)

- **CSES:** each id and title against the list on cses.fi/problemset.
- **Codeforces:** names, ratings and tags from the Codeforces API.
- **Kattis:** each problem's **Source & License** box. Most are CC BY-SA 3.0 (copy exactly, credit the author and contest). *Fence Orthogonality* says "For educational use only" and *Need for Speed* says "Restricted, used with permission", so both are our own words.
- **² CC BY 3.0** (*Single source shortest path, negative weights*, *Minimum Cut*): copying is allowed with credit, which is looser than CC BY-SA. But `SOURCES` (in `scripts/validate.ts` and its copy in the app, `app/services/content_rules.ts`) only knows `cc-by-sa-3.0` for Kattis today. Add `cc-by-3.0` there in the same change that adds these two, or write them in our own words.
- **AtCoder:** titles from the task pages.
- **SPOJ ¹:** the site shows a bot check, so the pages weren't opened. *UPDATEIT*, *KQUERYO* and *PRINT* were confirmed through search results. The other nine come from the research bank. Open each one in a browser before writing it.

**Not checked yet:** the constraints (re-read them on the judge page when you add the problem), and the tiers of CSES and SPOJ problems, which are estimates. Codeforces: ≤ 1400 easy, 1500–1999 medium, ≥ 2000 hard. Kattis: its own Easy / Medium / Hard label.

## ³ The easy round

The first round gave most techniques only medium or hard problems. The easy round adds 28 easy ones, all from sites whose statements we can copy. It fills 14 techniques that had none (tree DP, bitmask DP, matrix power, LCA, SCC, Bellman-Ford, max flow, bipartite matching, bridges, functional graphs, GCD, modular inverse, floor blocks, classic D&C). The other 14 add a second easy problem to the techniques beginners meet first (tree DP, BFS, flood fill, bipartite, DSU, binary search, two pointers, prefix sums, greedy, ad hoc).

**Still no easy problem:** 51 techniques, nearly all advanced ones: DP optimizations, SOS, digit, profile, 2-SAT, Euler, most geometry past the primitives, the big-number algorithms, CDQ and parallel binary search, and every segment tree beyond point updates. None of the allowed sites has an easy problem for them, so their gentlest problem is medium.

**Why it's this technique** is an answer key in our own words. It's not shown before the player answers.

## Picks to grade generously

- **CDQ** (`cf-1093e`, `cf-641e`): Codeforces tags both only "data structures". CDQ is one valid approach, so accept the data-structure answer too.
- `kattis-birthday` (bridges) also passes by removing each edge and re-checking, at its sizes. `cses-1682` (SCC) needs only two DFS runs, not a full SCC labelling.
- `cf-55e` (point in convex polygon) also needs two pointers. `cses-3396` (Miller–Rabin) also passes with trial division to 10⁶. `cf-1430e` (inversions) is usually solved with a Fenwick tree.
- **Half-plane intersection:** these two (Big Brother, Marshland Rescues) are the only ones found on the allowed sites.

## Dynamic Programming

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| Linear / 1D DP | `cses-1633`, `atcoder-dp-c`, `cses-1746`, `atcoder-dp-a`, `cf-455a`, `cf-1324e` | — enough already | | | | | |
| Coin change (unbounded, min or count) | `cses-1635`, `cses-1634`, `cses-1636` | — enough already | | | | | |
| 0/1 knapsack | `atcoder-dp-e`, `cses-1158` | — enough already | | | | | |
| Grid / 2D DP | `cses-1638` | [Working out](https://codeforces.com/problemset/problem/429/B) `cf-429b` | Codeforces | cf 1600 | medium | exact | Four corner tables; try every meeting cell in both crossing directions. |
| Two sequences (LCS / edit distance) | `cses-1639` | [Longest Common Subsequence](https://cses.fi/problemset/task/3403) `cses-3403` | CSES | estimate E | easy | exact | LCS over integers; O(nm) table, then backtrack. |
| Longest increasing subsequence | `cses-1145` | [Mysterious Present](https://codeforces.com/problemset/problem/4/D) `cf-4d` | Codeforces | cf 1700 | medium | exact | Sort by width; O(n^2) chain DP with parent pointers. |
| Interval DP (dp[l][r]) | `cses-1097`, `cf-1132f` | — enough already | | | | | |
| Bitmask DP (n·2^n) | `cses-1653`, `atcoder-dp-o` | [Vitamins](https://codeforces.com/problemset/problem/1042/B) `cf-1042b` ³ | Codeforces | cf 1200 | easy | exact | 3 vitamins = 8 masks: dp[mask] = cheapest set of juices covering it. |
| Submask enumeration (3^n) | `atcoder-dp-u` | [Rotate Columns (hard version)](https://codeforces.com/problemset/problem/1209/E2) `cf-1209e2` | Codeforces | cf 2500 | hard | exact | Keep the best n rows; dp over masks of rows, enumerating submasks per column (3^n). |
| Profile / broken-profile DP | `cses-2181` | [Xenia and Dominoes](https://codeforces.com/problemset/problem/342/D) `cf-342d` | Codeforces | cf 2100 | hard | exact | 3 x n board with dominoes: profile DP over 3-bit column masks. |
| Digit DP | `cses-2220` | [Classy Numbers](https://codeforces.com/problemset/problem/1036/C) `cf-1036c` | Codeforces | cf 1900 | medium | exact | Digit DP over at most 3 nonzero digits, f(R) - f(L-1). |
| DP on trees | `atcoder-dp-p` | [Parsa's Humongous Tree](https://codeforces.com/problemset/problem/1528/A) `cf-1528a` | Codeforces | cf 1600 | medium | exact | Only interval endpoints matter: dp[v][left or right end]. |
| 〃 |  | [Subordinates](https://cses.fi/problemset/task/1674) `cses-1674` ³ | CSES | estimate E | easy | exact | Subtree sizes: dp[v] = sum over children + 1, in one DFS. |
| 〃 |  | [White-Black Balanced Subtrees](https://codeforces.com/problemset/problem/1676/G) `cf-1676g` ³ | Codeforces | cf 1300 | easy | exact | Black minus white for every subtree in one DFS; count the zeros. |
| Rerooting (answer for every root) | `atcoder-dp-v` | [Tree Distances II](https://cses.fi/problemset/task/1133) `cses-1133` | CSES | estimate M | medium | exact | Sum of distances for every root: subtree sums, then move the root across each edge. |
| DP on a DAG (topological order) | `atcoder-dp-g` | [Game Routes](https://cses.fi/problemset/task/1681) `cses-1681` | CSES | estimate E | easy | exact | Count paths 1 -> n in topological order, mod 1e9+7. |
| Probability / expected-value DP | `atcoder-dp-j` | [Dice Probability](https://cses.fi/problemset/task/1725) `cses-1725` | CSES | estimate E | easy | exact | dp[throws][sum], each face 1/6; answer the sum range. |
| DP over sorted special points (+ combinatorics) | `atcoder-dp-y` | [Gerald and Giant Chess](https://codeforces.com/problemset/problem/559/C) `cf-559c` | Codeforces | cf 2200 | hard | exact | Sort the black cells; paths to each avoiding earlier ones via binomials (inclusion-exclusion). |
| Optimization: monotonic deque | `cf-1077f2` | [Watching Fireworks is Fun](https://codeforces.com/problemset/problem/372/C) `cf-372c` | Codeforces | cf 2100 | hard | exact | Each firework: dp over positions with a sliding-window max of width 2\*d\*dt. |
| Optimization: convex hull trick | `atcoder-dp-z` | [Monster Game I](https://cses.fi/problemset/task/2084) `cses-2084` | CSES | estimate H | hard | exact | dp[i] = min_j dp[j] + s_i \* f_j with monotone slopes: lines in a deque. |
| Optimization: divide & conquer DP | `cses-2086` | [Houses and Schools](https://cses.fi/problemset/task/2087) `cses-2087` | CSES | estimate H | hard | exact | k schools on a line, convex segment cost: divide & conquer on the split point. |
| Optimization: Knuth | — | [Knuth Division](https://cses.fi/problemset/task/2088) `cses-2088` | CSES | estimate H | hard | exact | Split cost = range sum, n <= 5000: O(n^3) dies, monotone opt (Knuth) gives O(n^2). |
| 〃 |  | [Breaking String](https://www.spoj.com/problems/BRKSTRNG/) `spoj-brkstrng` | SPOJ | estimate H | hard | **own words** · page not opened ¹ | Cut points cost the current length: interval DP with Knuth's bound on the split. |
| Sum over subsets (SOS) DP | — | [SOS Bit Problem](https://cses.fi/problemset/task/1654) `cses-1654` | CSES | estimate H | hard | exact | Subset and superset sums over 2^20 masks (zeta transform). |
| 〃 |  | [Compatible Numbers](https://codeforces.com/problemset/problem/165/E) `cf-165e` | Codeforces | cf 2200 | hard | exact | For each a, any submask of ~a present? SOS propagation over 2^22. |
| Matrix exponentiation of a recurrence | `cses-1096` | [Magic Gems](https://codeforces.com/problemset/problem/1117/D) `cf-1117d` | Codeforces | cf 2100 | hard | exact | f(n) = f(n-1) + f(n-M), N up to 1e18: M x M companion matrix power. |
| 〃 |  | [Fibonacci Numbers](https://cses.fi/problemset/task/1722) `cses-1722` ³ | CSES | estimate E | easy | exact | n up to 1e18: 2 x 2 matrix power of the Fibonacci step. |

## Graphs

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| BFS (unweighted shortest path) | `cf-877d`, `cses-1667` | [Labyrinth](https://cses.fi/problemset/task/1193) `cses-1193` ³ | CSES | estimate E | easy | exact | Grid BFS from A; walk the parents back to print the moves. |
| 〃 |  | [Hiding Places](https://open.kattis.com/problems/hidingplaces) `kattis-hidingplaces` ³ | Kattis | kattis 1.6 (easy) | easy | exact (CC BY-SA 3.0: David Sturgill, Baylor Competitive Learning course) | Knight moves: BFS distances from the start, list the farthest squares. |
| Multi-source BFS | `cses-1194` | [Nearest Opposite Parity](https://codeforces.com/problemset/problem/1272/E) `cf-1272e` | Codeforces | cf 1900 | medium | exact | Reverse the jump edges; one BFS from all opposite-parity sources. |
| 0-1 BFS | `cf-1063b` | [Three States](https://codeforces.com/problemset/problem/590/C) `cf-590c` | Codeforces | cf 2200 | hard | exact | Three 0-1 BFS runs (road cell 0, '.' 1); combine at a meeting cell. |
| DFS / flood fill / components | — | [Counting Rooms](https://cses.fi/problemset/task/1192) `cses-1192` | CSES | estimate E | easy | exact | Each flood fill is one room. |
| 〃 |  | [Building Roads](https://cses.fi/problemset/task/1666) `cses-1666` | CSES | estimate E | easy | exact | Count components; connect them with components - 1 roads. |
| 〃 |  | [Counting Stars](https://open.kattis.com/problems/countingstars) `kattis-countingstars` ³ | Kattis | kattis 2.2 (easy) | easy | exact (CC BY-SA 3.0: Greg Hamerly, ICPC Dress Rehearsal 2012) | One flood fill per star. |
| Cycle detection | — | [Round Trip](https://cses.fi/problemset/task/1669) `cses-1669` | CSES | estimate E | easy | exact | Undirected: a back edge to a non-parent closes a cycle. |
| 〃 |  | [Round Trip II](https://cses.fi/problemset/task/1678) `cses-1678` | CSES | estimate M | medium | exact | Directed: three-colour DFS; an edge into a grey vertex closes a cycle. |
| Bipartite check (2-colouring) | `cses-1668` | [Beautiful Graph](https://codeforces.com/problemset/problem/1093/D) `cf-1093d` | Codeforces | cf 1700 | medium | exact | Per component, 2-colour: 2^a + 2^b ways; multiply; odd cycle -> 0. |
| 〃 |  | [Mahmoud and Ehab and the bipartiteness](https://codeforces.com/problemset/problem/862/B) `cf-862b` ³ | Codeforces | cf 1300 | easy | exact | A tree is bipartite: \|A\| \* \|B\| - (n - 1) edges can still be added. |
| Topological sort | `cf-510c` | [Course Schedule](https://cses.fi/problemset/task/1679) `cses-1679` | CSES | estimate E | easy | exact | Kahn's algorithm; fewer than n output means a cycle. |
| Dijkstra | `cses-1671` | [Flight Discount](https://cses.fi/problemset/task/1195) `cses-1195` | CSES | estimate M | medium | exact | State (city, coupon used) Dijkstra, or forward + reverse and halve each edge. |
| Bellman-Ford (negative edges / cycles) | `cses-1673` | [Cycle Finding](https://cses.fi/problemset/task/1197) `cses-1197` | CSES | estimate M | medium | exact | Start all distances at 0; a relaxation on round n is on or leads to a negative cycle. |
| 〃 |  | [Single source shortest path, negative weights](https://open.kattis.com/problems/shortestpath3) `kattis-shortestpath3` ³ | Kattis | kattis 1.9 (easy) | easy | exact once `cc-by-3.0` is in `SOURCES` ² (CC BY 3.0: Per Austrin, KTH CSC Popup 2005) | Negative weights: Bellman-Ford, then -Infinity for anything a negative cycle reaches. |
| Floyd-Warshall (all pairs) | `cses-1672` | [Greg and Graph](https://codeforces.com/problemset/problem/295/B) `cf-295b` | Codeforces | cf 1700 | medium | exact | Reverse deletions into additions: exactly Floyd's k loop. |
| Minimum spanning tree (Kruskal / Prim) | `cses-1675`, `cf-1095f` | — enough already | | | | | |
| Disjoint set union | — | [Road Construction](https://cses.fi/problemset/task/1676) `cses-1676` | CSES | estimate E | easy | exact | DSU with sizes: component count and largest component after each road. |
| 〃 |  | [Path Queries](https://codeforces.com/problemset/problem/1213/G) `cf-1213g` | Codeforces | cf 1800 | medium | exact | Sort edges and queries by weight; merging sizes a, b adds a\*b pairs. |
| 〃 |  | [News Distribution](https://codeforces.com/problemset/problem/1167/C) `cf-1167c` ³ | Codeforces | cf 1400 | easy | exact | Union each group; the answer is the size of the user's set. |
| LCA / binary lifting | — | [Company Queries II](https://cses.fi/problemset/task/1688) `cses-1688` | CSES | estimate M | medium | exact | LCA: equalize depths, then lift both. |
| 〃 |  | [Distance Queries](https://cses.fi/problemset/task/1135) `cses-1135` | CSES | estimate M | medium | exact | dist = depth[u] + depth[v] - 2 depth[lca]. |
| 〃 |  | [Company Queries I](https://cses.fi/problemset/task/1687) `cses-1687` ³ | CSES | estimate E | easy | exact | k-th boss up the chain: binary lifting jumps of 2^j. |
| Tree diameter / centers | — | [Tree Diameter](https://cses.fi/problemset/task/1131) `cses-1131` | CSES | estimate E | easy | exact | Two BFS/DFS passes. |
| 〃 |  | [Tree Distances I](https://cses.fi/problemset/task/1132) `cses-1132` | CSES | estimate M | medium | exact | Farthest node from v is an end of a diameter: max of the two distances. |
| Bridges / articulation points | `cses-2076`, `cf-1000e` | [Birthday Party](https://open.kattis.com/problems/birthday) `kattis-birthday` ³ | Kattis | kattis 2.6 (easy) | easy | exact (CC BY-SA 3.0: Andriy Katkov, 2014 Virginia Tech High School Programming Contest) | Would breaking any one link split the group? A bridge check (brute force also fits). |
| Strongly connected components | — | [Planets and Kingdoms](https://cses.fi/problemset/task/1683) `cses-1683` | CSES | estimate M | medium | exact | Label SCCs (Kosaraju / Tarjan). |
| 〃 |  | [Checkposts](https://codeforces.com/problemset/problem/427/C) `cf-427c` | Codeforces | cf 1700 | medium | exact | Cheapest node per SCC; ways = product of counts of the minimum. |
| 〃 |  | [Flight Routes Check](https://cses.fi/problemset/task/1682) `cses-1682` ³ | CSES | estimate E | easy | exact | Strongly connected iff 1 reaches all in G and in reversed G; else print a failing pair. |
| 2-SAT | `cses-1684` | [The Door Problem](https://codeforces.com/problemset/problem/776/D) `cf-776d` | Codeforces | cf 2000 | hard | exact | Each door's two switches must XOR to its state: 2-SAT (or parity DSU). |
| Euler path / circuit | — | [Mail Delivery](https://cses.fi/problemset/task/1691) `cses-1691` | CSES | estimate M | medium | exact | Euler circuit with Hierholzer; every degree even and connected. |
| 〃 |  | [Teleporters Path](https://cses.fi/problemset/task/1693) `cses-1693` | CSES | estimate M | medium | exact | Directed Euler path 1 -> n; check in/out balance. |
| Max flow / min cut | `cses-1694` | [Police Chase](https://cses.fi/problemset/task/1695) `cses-1695` | CSES | estimate H | hard | exact | Min cut = max flow; read the cut from the residual graph. |
| 〃 |  | [Minimum Cut](https://open.kattis.com/problems/mincut) `kattis-mincut` ³ | Kattis | kattis 2.4 (easy) | easy | exact once `cc-by-3.0` is in `SOURCES` ² (CC BY 3.0: Per Austrin, KTH CSC Popup 2006) | Max flow, then the vertices the source still reaches form the cut. |
| Bipartite matching | — | [School Dance](https://cses.fi/problemset/task/1696) `cses-1696` | CSES | estimate M | medium | exact | Boys and girls: maximum bipartite matching (Kuhn or flow). |
| 〃 |  | [Array and Operations](https://codeforces.com/problemset/problem/498/C) `cf-498c` | Codeforces | cf 2100 | hard | exact | Good pairs join odd and even indices: matching / flow per prime. |
| 〃 |  | [Paintball](https://open.kattis.com/problems/paintball) `kattis-paintball` ³ | Kattis | kattis 2.5 (easy) | easy | exact (CC BY-SA 3.0: Lukáš Poláček, KTH Challenge 2011) | Everyone hit exactly once: a perfect matching from shooters to targets. |
| Functional graph (out-degree 1) | — | [Planets Cycles](https://cses.fi/problemset/task/1751) `cses-1751` | CSES | estimate M | medium | exact | Every planet has one successor: tail length + cycle length. |
| 〃 |  | [Mouse Hunt](https://codeforces.com/problemset/problem/1027/D) `cf-1027d` | Codeforces | cf 1700 | medium | exact | Out-degree 1: one trap per cycle, at its cheapest room. |
| 〃 |  | [Badge](https://codeforces.com/problemset/problem/1020/B) `cf-1020b` ³ | Codeforces | cf 1000 | easy | exact | Each student points to one other: walk from each start until a repeat. |

## Computational Geometry

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| Cross product / orientation test | `cses-2189` | [Bicycle Race](https://codeforces.com/problemset/problem/659/D) `cf-659d` | Codeforces | cf 1500 | medium | exact | Count the left turns along the track: the sign of a cross product per corner. |
| Segment intersection | `cses-2190` | [Line Segment Intersection](https://open.kattis.com/problems/segmentintersection) `kattis-segmentintersection` | Kattis | kattis 4.5 (medium) | medium | exact (CC BY-SA 3.0: Per Austrin, KTH CSC Popup 2005) | Print the point or the overlap; degenerate segments are the trap. |
| Point in polygon (ray casting / winding) | `kattis-pointinpolygon` | [Point in Polygon](https://cses.fi/problemset/task/2192) `cses-2192` | CSES | estimate M | medium | exact | Ray casting, n\*m = 1e6; check the boundary first. |
| Point in convex polygon, O(log n) | `cf-166b` | [Very simple problem](https://codeforces.com/problemset/problem/55/E) `cf-55e` | Codeforces | cf 2500 | hard | exact | Convex polygon, many points: O(log n) fan binary search per point. |
| Shoelace area / Pick's theorem | `cses-2193`, `kattis-polygonarea` | — enough already | | | | | |
| Convex hull | `cses-2195`, `cf-1142c`, `kattis-convexhull` | — enough already | | | | | |
| Rotating calipers | `kattis-roberthood` | [Fence Orthogonality](https://open.kattis.com/problems/fenceortho) `kattis-fenceortho` | Kattis | kattis 4.2 (medium) | medium | **own words** (CTU Open 2013: “For educational use only”) | Minimum-perimeter enclosing rectangle has a side on a hull edge: four calipers. |
| Closest pair of points | `cses-2194` | [Minimum Sum](https://codeforces.com/problemset/problem/120/J) `cf-120j` | Codeforces | cf 1900 | medium | exact | Fold into one quadrant, reflect, then closest pair. |
| Line sweep | `cses-1741` | [Intersection Points](https://cses.fi/problemset/task/1740) `cses-1740` | CSES | estimate H | hard | exact | Sweep x with events; a BIT over y counts crossings. |
| Angular / polar sort | `cf-598c` | [New Year and Castle Construction](https://codeforces.com/problemset/problem/1284/E) `cf-1284e` | Codeforces | cf 2500 | hard | exact | Around each point, sort the others by angle; count with two pointers. |
| Manhattan distance via 45° rotation | `atcoder-abc178-e` | [Maximum Manhattan Distances](https://cses.fi/problemset/task/3410) `cses-3410` | CSES | estimate M | medium | exact | Keep min/max of x+y and x-y after each insert. |
| Circles (intersection, enclosing circle) | `cf-1059d` | [Area of Two Circles' Intersection](https://codeforces.com/problemset/problem/600/D) `cf-600d` | Codeforces | cf 2000 | hard | exact | Area of two circles' intersection: two circular segments; long double precision. |
| Half-plane intersection | — | [Big Brother](https://open.kattis.com/problems/bigbrother) `kattis-bigbrother` | Kattis | kattis 4.4 (medium) | medium | exact (CC BY-SA 3.0: Jimmy Mårdell, NCPC 2020) | Polygon kernel = intersection of the half-planes of its edges; output its area. |
| 〃 |  | [Marshland Rescues](https://open.kattis.com/problems/marshlandrescues) `kattis-marshlandrescues` | Kattis | kattis 5.8 (hard) | hard | exact (CC BY-SA 3.0: Finn Lidbetter, MAPS 2019) | Listed by the USACO Guide under half-plane intersection (hard). |
| Minkowski sum | — | [Geometers Anonymous Club](https://codeforces.com/problemset/problem/1195/F) `cf-1195f` | Codeforces | cf 2500 | hard | exact | Minkowski sum's vertices = union of edge directions; distinct values in a range (offline BIT). |
| 〃 |  | [Mogohu-Rea Idol](https://codeforces.com/problemset/problem/87/E) `cf-87e` | Codeforces | cf 2600 | hard | exact | Sum of three convex polygons; point-in-convex-polygon on the sum for 3\*h. |

## Number Theory

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| GCD / LCM | `cf-1033d` | [Row GCD](https://codeforces.com/problemset/problem/1458/A) `cf-1458a` **added** | Codeforces | cf 1600 | medium | exact | gcd(a1 + b, a2 - a1, a3 - a1, ...): differences precomputed once. |
| 〃 |  | [Common Divisors](https://codeforces.com/problemset/problem/1203/C) `cf-1203c` **added** ³ | Codeforces | cf 1300 | easy | exact | Common divisors of all = divisors of the gcd; count them up to its square root. |
| Extended Euclid / linear Diophantine | `cf-7c` | [S = 1](https://atcoder.jp/contests/abc340/tasks/abc340_f) `atcoder-abc340-f` **added** | AtCoder | ABC 340 F | medium | **own words** | \|XB - YA\| = 2: solvable iff gcd divides 2; extended Euclid scaled. |
| Binary (fast) exponentiation | `cses-1712`, `cses-1095` | — enough already | | | | | |
| Modular inverse | — | [Santa's Bot](https://codeforces.com/problemset/problem/1279/D) `cf-1279d` **added** | Codeforces | cf 1700 | medium | exact | Probability as a fraction mod 998244353: multiply by inverses. |
| 〃 |  | [Fafa and Ancient Alphabet](https://codeforces.com/problemset/problem/935/D) `cf-935d` **added** | Codeforces | cf 1900 | medium | exact | Probability mod 1e9+7 digit by digit; divisions become inverses. |
| 〃 |  | [Modular Arithmetic](https://open.kattis.com/problems/modulararithmetic) `kattis-modulararithmetic` **added** ³ | Kattis | kattis 2.3 (easy) | easy | exact (CC BY-SA 3.0: Per Austrin, KTH CSC Popup 2005) | Division mod n: multiply by the inverse (extended Euclid); -1 when it doesn't exist. |
| Sieve of Eratosthenes | `cf-26a` | [Noldbach problem](https://codeforces.com/problemset/problem/17/A) `cf-17a` **added** | Codeforces | cf 1000 | easy | exact | Sieve to n, then check neighbouring-prime sums + 1. |
| Smallest-prime-factor / linear sieve | `cf-1366d` | [Enlarge GCD](https://codeforces.com/problemset/problem/1034/A) `cf-1034a` **added** | Codeforces | cf 1800 | medium | exact | Divide by the gcd; most frequent prime via an SPF / linear sieve to 1.5e7. |
| Trial division up to √n | `cf-1294c` | [Primes and Multiplication](https://codeforces.com/problemset/problem/1228/C) `cf-1228c` **added** | Codeforces | cf 1700 | medium | exact | Factor x by trial division; Legendre sums for each prime; fast power. |
| Segmented sieve | — | [Prime Generator](https://www.spoj.com/problems/PRIME1/) `spoj-prime1` **added** | SPOJ | estimate M | medium | **own words** · page not opened ¹ | n <= 1e9, window <= 1e5: primes up to sqrt(n) mark the window. |
| 〃 |  | [Prime Intervals](https://www.spoj.com/problems/PRINT/) `spoj-print` **added** | SPOJ | estimate M | medium | **own words** | Primes in [L, U] with U up to 2^31, U - L <= 1e6: segmented sieve. |
| Divisor count / sum | `cses-1713` | [Divisor Analysis](https://cses.fi/problemset/task/2182) `cses-2182` **added** | CSES | estimate H | hard | exact | Count, sum and product of divisors from the prime powers; exponent mod p-1. |
| Harmonic loop over multiples (n log n) | `cses-1081` | [Short Task](https://codeforces.com/problemset/problem/1512/G) `cf-1512g` **added** | Codeforces | cf 1700 | medium | exact | sigma(n) for all n <= 1e7 by looping over multiples, then invert. |
| Euler's totient | `cf-1295d` | [Euler Totient Function](https://www.spoj.com/problems/ETF/) `spoj-etf` **added** | SPOJ | estimate E | easy | **own words** · page not opened ¹ | phi(n) per query by trial division, or a phi sieve. |
| Chinese remainder theorem | — | [Remainders Game](https://codeforces.com/problemset/problem/687/B) `cf-687b` **added** | Codeforces | cf 1800 | medium | exact | x mod k known iff k divides lcm(c_i): CRT reasoning on k's prime powers. |
| 〃 |  | [Chinese Remainder Theorem (non-relatively prime moduli)](https://open.kattis.com/problems/generalchineseremainder) `kattis-generalchineseremainder` **added** | Kattis | kattis 2.5 (easy) | easy | exact (CC BY-SA 3.0: Per Austrin, KTH CSC Popup 2005) | Two congruences with non-coprime moduli: generalised CRT. |
| Binomials mod p (factorials + inverses) | `cses-1079` | [Distributing Apples](https://cses.fi/problemset/task/1716) `cses-1716` **added** | CSES | estimate E | easy | exact | Stars and bars: C(n+m-1, n-1) with factorials and inverses. |
| Lucas' theorem | — | [The Ultimate Riddle](https://www.spoj.com/problems/DCEPC13D/) `spoj-dcepc13d` **added** | SPOJ | estimate H | hard | **own words** · page not opened ¹ | C(N, R) mod square-free M: Lucas mod each small prime, then CRT. |
| 〃 |  | [Tricolor Pyramid](https://atcoder.jp/contests/arc117/tasks/arc117_c) `atcoder-arc117-c` **added** | AtCoder | ARC 117 C, 600 pts | hard | **own words** | Top colour = signed sum of C(n-1, i) \* c_i mod 3: Lucas mod 3. |
| Inclusion–exclusion | `cses-2185` | [Count GCD](https://codeforces.com/problemset/problem/1750/D) `cf-1750d` **added** | Codeforces | cf 1800 | medium | exact | <= 9 distinct primes per step: 2^9 inclusion-exclusion counts. |
| Möbius function | `cses-2417` | [Coprime Subsequences](https://codeforces.com/problemset/problem/803/F) `cf-803f` **added** | Codeforces | cf 2000 | hard | exact | Coprime subsequences = sum mu(d) \* (2^cnt_d - 1). |
| Miller–Rabin primality | `spoj-pon (draft)` | [Next Prime](https://cses.fi/problemset/task/3396) `cses-3396` **added** | CSES | estimate M | medium | exact | n <= 1e12: test candidates upward (Miller-Rabin, or trial division to 1e6). |
| Pollard's rho factorization | — | [Integer Factorization (20 digits)](https://www.spoj.com/problems/FACT1/) `spoj-fact1` **added** | SPOJ | estimate H | hard | **own words** · page not opened ¹ | N < 1e20: Pollard rho + Miller-Rabin; sqrt(N) rules out trial division. |
| 〃 |  | [Integer Factorization (29 digits)](https://www.spoj.com/problems/FACT2/) `spoj-fact2` **added** | SPOJ | estimate H | hard | **own words** · page not opened ¹ | Up to 29 digits: Pollard rho with big-number multiplication. |
| Discrete log (baby-step giant-step) | — | [Power Modulo Inverted](https://www.spoj.com/problems/MOD/) `spoj-mod` **added** | SPOJ | estimate H | hard | **own words** · page not opened ¹ | Find x with x^y = z: baby-step giant-step with the non-coprime reduction. |
| 〃 |  | [Lunar New Year and a Recursive Sequence](https://codeforces.com/problemset/problem/1106/F) `cf-1106f` **added** | Codeforces | cf 2400 | hard | exact | Discrete log base 3 + matrix power on exponents + linear congruence. |
| floor(n/i) blocks, O(√n) | `cses-1082` | [Sum of Remainders](https://codeforces.com/problemset/problem/616/E) `cf-616e` **added** | Codeforces | cf 2200 | hard | exact | n mod i = n - i\*floor(n/i), summed over O(sqrt n) blocks. |
| 〃 |  | [Everyone is a Winner!](https://codeforces.com/problemset/problem/1263/C) `cf-1263c` **added** ³ | Codeforces | cf 1400 | easy | exact | All distinct floor(n/k): only O(sqrt n) of them. |

## Binary Search / Divide & Conquer

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| Binary search on a sorted array (lower/upper bound) | `cf-706b` | [Worms](https://codeforces.com/problemset/problem/474/B) `cf-474b` **added** | Codeforces | cf 1200 | easy | exact | Prefix sums of pile sizes, lower_bound per query. |
| 〃 |  | [Queries about less or equal elements](https://codeforces.com/problemset/problem/600/B) `cf-600b` **added** ³ | Codeforces | cf 1300 | easy | exact | Sort a; upper_bound for each b_j. |
| Binary search on the answer | `cf-1486d`, `cf-1117c`, `cf-1679d`, `cses-1085`, `cses-1620` | [Maximum Median](https://codeforces.com/problemset/problem/1201/C) `cf-1201c` **added** ³ | Codeforces | cf 1400 | easy | exact | The cost to lift the upper half to x grows with x: binary search x. |
| Binary search on real numbers | `cf-782b` | [Need for Speed](https://open.kattis.com/problems/speed) `kattis-speed` **added** | Kattis | kattis 3.0 (medium) | medium | **own words** (ICPC World Finals 2017: “Restricted, used with permission”) | Binary search the constant c: total time decreases as c grows. |
| Ternary search (unimodal) | `cf-439d` | [Weakness and Poorness](https://codeforces.com/problemset/problem/578/C) `cf-578c` **added** | Codeforces | cf 2000 | hard | exact | Weakness is convex in x: real ternary search, Kadane inside. |
| k-th element via binary search on value | `cses-2422` | [Multiplication Table](https://codeforces.com/problemset/problem/448/D) `cf-448d` **added** | Codeforces | cf 1800 | medium | exact | k-th in an n x m table: binary search on value, count per row. |
| Meet in the middle | `cses-1628`, `cf-585d` | — enough already | | | | | |
| Merge sort / inversion counting | `spoj-invcnt (draft)` | [String Reversal](https://codeforces.com/problemset/problem/1430/E) `cf-1430e` **added** | Codeforces | cf 1900 | medium | exact | Map to the target permutation; adjacent swaps = inversions. |
| Classic divide & conquer | `cf-429d` | [Painting Fence](https://codeforces.com/problemset/problem/448/C) `cf-448c` **added** | Codeforces | cf 1900 | medium | exact | Split at the minimum: all vertical vs horizontal strokes then recurse. |
| 〃 |  | [Masha and a Beautiful Tree](https://codeforces.com/problemset/problem/1741/D) `cf-1741d` **added** ³ | Codeforces | cf 1300 | easy | exact | Recurse on halves; swap when the left half holds the bigger values; count swaps. |
| CDQ / offline divide & conquer | — | [Intersection of Permutations](https://codeforces.com/problemset/problem/1093/E) `cf-1093e` **added** | Codeforces | cf 2400 | hard | exact | Offline time x position x value: CDQ divide & conquer (or BIT of sorted lists). |
| 〃 |  | [Little Artem and Time Machine](https://codeforces.com/problemset/problem/641/E) `cf-641e` **added** | Codeforces | cf 2000 | hard | exact | Time-travelling multiset: offline D&C over time (or a map of BITs). |
| Parallel binary search | `cses-2101` | [Stamp Rally](https://atcoder.jp/contests/agc002/tasks/agc002_d) `atcoder-agc002-d` **added** | AtCoder | AGC 002 D | hard | **own words** | For every query, the first edge prefix that is enough: parallel BS with DSU rebuilds. |
| Two pointers / sliding window | `cf-279b` | [Subarray Sums I](https://cses.fi/problemset/task/1660) `cses-1660` **added** | CSES | estimate E | easy | exact | Positive values: sliding window for sum x. |
| 〃 |  | [Sum of Two Values](https://cses.fi/problemset/task/1640) `cses-1640` **added** ³ | CSES | estimate E | easy | exact | Sort with indices; move two pointers in from both ends. |

## Segment Tree / Range Queries

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| Prefix sums (static) | `cses-1646` | [Forest Queries](https://cses.fi/problemset/task/1652) `cses-1652` **added** | CSES | estimate E | easy | exact | Static grid: 2D prefix sums. |
| 〃 |  | [Range Xor Queries](https://cses.fi/problemset/task/1650) `cses-1650` **added** ³ | CSES | estimate E | easy | exact | XOR is its own inverse: prefix XORs answer each range. |
| Sparse table (static RMQ) | `cses-1647` | [Range Minimum Query](https://www.spoj.com/problems/RMQSQ/) `spoj-rmqsq` **added** | SPOJ | estimate E | easy | **own words** · page not opened ¹ | Static range minimum: sparse table, O(1) per query. |
| Fenwick tree (BIT) | `cses-1648` | [Enemy is weak](https://codeforces.com/problemset/problem/61/E) `cf-61e` **added** | Codeforces | cf 1900 | medium | exact | Greater-on-the-left x smaller-on-the-right with two BIT sweeps. |
| BIT on a difference array (range add, point query) | `cses-1651` | [Update the array !](https://www.spoj.com/problems/UPDATEIT/) `spoj-updateit` **added** | SPOJ | estimate E | easy | **own words** | All updates come before the queries, so a plain difference array is enough: added with prefix sums as the intended answer (BIT on the difference array accepted). This technique still needs a second problem with updates and queries mixed, e.g. [Propagating tree](https://codeforces.com/problemset/problem/383/C) (cf 2000). |
| Segment tree: point update, range query | `cses-1649` | [Distinct Characters Queries](https://codeforces.com/problemset/problem/1234/D) `cf-1234d` **added** | Codeforces | cf 1600 | medium | exact | Point update, range OR of 26-bit masks; popcount. |
| Segment tree with a custom merged node | `cf-339d`, `cses-1190` | — enough already | | | | | |
| Lazy propagation (range update, range query) | `cf-52c`, `cses-1735` | — enough already | | | | | |
| Segment tree descent (first ≥ x / k-th) | `cses-1143` | [List Removals](https://cses.fi/problemset/task/1749) `cses-1749` **added** | CSES | estimate M | medium | exact | k-th remaining element: descend a count tree. |
| Offline sort + BIT sweep | `cses-1734` | [Mishka and Interesting sum](https://codeforces.com/problemset/problem/703/D) `cf-703d` **added** | Codeforces | cf 2100 | hard | exact | XOR of values with even count = XOR of all XOR distinct; offline by right end + BIT. |
| Merge sort tree | — | [K-Query Online](https://www.spoj.com/problems/KQUERYO/) `spoj-kqueryo` **added** | SPOJ | estimate H | hard | **own words** | Forced online 'count > k in [i, j]': merge sort tree + binary search. |
| 〃 |  | [Army Creation](https://codeforces.com/problemset/problem/813/E) `cf-813e` **added** | Codeforces | cf 2200 | hard | exact | Forced online: count prev_k[i] < l in [l, r] with a merge sort tree. |
| Persistent segment tree | `cses-1737` | [K-th Number](https://www.spoj.com/problems/MKTHNUM/) `spoj-mkthnum` **added** | SPOJ | estimate H | hard | **own words** · page not opened ¹ | k-th smallest in a range: persistent prefix-count trees. |
| Segment tree beats / amortized range ops | `cf-438d` | [SUM and REPLACE](https://codeforces.com/problemset/problem/920/F) `cf-920f` **added** | Codeforces | cf 2000 | hard | exact | d(x) reaches <= 2 fast; skip segments whose max <= 2. |
| 2D BIT / segment tree | — | [Forest Queries II](https://cses.fi/problemset/task/1739) `cses-1739` **added** | CSES | estimate M | medium | exact | Grid with updates: 2D BIT. |
| 〃 |  | [The Untended Antiquity](https://codeforces.com/problemset/problem/869/E) `cf-869e` **added** | Codeforces | cf 2400 | hard | exact | Random hash per rectangle, 2D BIT range add, compare point values. |
| Dynamic (implicit) segment tree / compression | `cf-817f` | [Physical Education Lessons](https://codeforces.com/problemset/problem/915/E) `cf-915e` **added** | Codeforces | cf 2300 | hard | exact | n up to 1e9: dynamic segment tree (or compression / interval set). |
| Mo's algorithm (offline sqrt) | `cf-86d` | [XOR and Favorite Number](https://codeforces.com/problemset/problem/617/E) `cf-617e` **added** | Codeforces | cf 2200 | hard | exact | Count subarrays with XOR k in a range: Mo's with prefix XOR counts. |

## None of these (greedy / ad hoc)

| Technique | In the bank | New problem | Site | Rating | Tier | Statement | Why it's this technique |
|---|---|---|---|---|---|---|---|
| Greedy | `cses-1629`, `cf-996a` | [Ferris Wheel](https://cses.fi/problemset/task/1090) `cses-1090` ³ | CSES | estimate E | easy | exact | Sort; pair the heaviest with the lightest when they fit. |
| 〃 |  | [Apartments](https://cses.fi/problemset/task/1084) `cses-1084` ³ | CSES | estimate E | easy | exact | Sort both lists; match each applicant to the smallest apartment that fits. |
| Ad hoc / math formula | — | [Number Spiral](https://cses.fi/problemset/task/1071) `cses-1071` | CSES | estimate E | easy | exact | Value at (y, x) of the spiral: a closed formula by the larger coordinate. |
| 〃 |  | [Two Knights](https://cses.fi/problemset/task/1072) `cses-1072` | CSES | estimate E | easy | exact | Two non-attacking knights on k x k: total pairs minus 4(k-1)(k-2). |
| 〃 |  | [Stick Lengths](https://cses.fi/problemset/task/1074) `cses-1074` ³ | CSES | estimate E | easy | exact | Sum of \|p - x\| is smallest at a median. |
| 〃 |  | [Missing Number](https://cses.fi/problemset/task/1083) `cses-1083` ³ | CSES | estimate E | easy | exact | Missing number = n(n+1)/2 minus the sum. |
