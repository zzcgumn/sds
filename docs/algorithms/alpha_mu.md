
# $\alpha\mu$ in natural mathematical language

This note focuses on the mathematical structure of the $\alpha\mu$ algorithm. The original papers contain a fair amount of background material on how the game of bridge works and they do also use a multi-objective notation that one would normally associate with optimising under competing objectives, a standard example would be optimising an investment portfolio where minimising risk and maximising the return are two desirable and conflicting objectives. This note also tries to highlight where optimising declarer play contains competing objectives.

Companion papers:
[The αμ Search Algorithm for the Game of Bridge](https://doi.org/10.48550/arXiv.1911.07960)
(Cazenave and Ventos) and
[Optimizing αμ](https://doi.org/10.48550/arXiv.2101.12639)
(Cazenave, Legras and Ventos). Full references are in the
[bibliography](problem_definition.md#bibliography).

## The setup

Declarer tries to maximise the chance to make the contract and declarer decisions points are called $Max$ nodes. Defender decisions are called $Min$ nodes as they try to achieve the opposite. 

Declarer's knowledge is contained in the belief space and we will treat all layouts in the belief space as an indexed set. We will use the term array and the computer science style notation $\left [l \right ]$ for and indexed set where $l_i = \left [ l  \right ] \left ( i \right )$. Cazenave and Ventos use the term vector, but this is not preferred as there is no addition or inner product. Cazenave and Ventos use the term possible worlds instead of belief space.

Defenders are pessimistically presumed to have perfect information.

Recall that a declarer play plan is a decision strategy $\pi$ that defenders are allowed to know. Applying $\pi$ to a layout $B$ creates a boolean variable $s \in \left \\{ 0, 1 \right \\}$ where $1$ means that the contract makes. Applying $\pi$ to all layouts $\left [B \right ]$ induces a boolean array $\left [ s \right ]$ which encodes whether the contract made for the layout $B_i$.

Declarer's alternatives - choices at $Max$ nodes - produce a set of arrays, one for each strategy still in play. Note that there will be only be a single array when there is only one declarer plan to choose between.

Layouts that are no longer possible cannot are marked with the placeholder symbol $x$. This allows us to compare arrays entry by entry at nodes above the current one, see the section about how the recursion works.

>> Continue to rewrite from here.

## What the vectors are, and where the objectives hide

A boolean vector over worlds **is** the indicator of a subset of worlds.
`[1 1 0]` means "this line wins in $`\{w_1, w_2\}`$ and loses in $w_3$." There is no
hidden second coordinate like variance or cost — the notation just dresses up
subsets as bit-vectors so that componentwise min/max are easy to write.

The multi-objective structure is nonetheless real: **the objectives are the worlds
themselves.** Treat it as an $n$-objective problem where objective $w$ is "win world
$w$." Max would love the all-ones vector, but committing to one line without knowing
the world forces trade-offs between worlds — cashing the ace wins when the king is
singleton offside, the finesse wins when the king is onside, and one line cannot do
both. So world "K onside" and world "K offside" are genuinely **competing
objectives**, reward against reward. A safety play is exactly a move that sacrifices
some winning worlds to secure others.

$$v(\sigma_1) \text{ dominates } v(\sigma_2) \iff \sigma_1 \text{ wins every world } \sigma_2 \text{ wins, plus at least one more.}$$

A **Pareto front** is the set of achievable non-dominated win-vectors — the lines
where you cannot pick up an extra world without dropping one.

## Why not collapse each vector to its win probability?

You can — **but only at the root.** The score of a vector is its mean,
$\text{score}(v) = \tfrac{1}{n}\sum_w v[w]$ (weight by world priors if not uniform),
and at the root declarer picks the move carrying the best-scoring vector. Below the
root you must keep the *whole front*, because of **non-locality**: the correct
weighting of the worlds is not known yet. As play continues, defender moves
eliminate worlds, so which components still count changes with depth. Scalarize too
early and you discard a vector that would have been optimal once you condition on
which worlds survive. The Pareto front is the sufficient statistic that lets you
postpone scalarization.

Contrast **PIMC**, which computes $`\tfrac{1}{n}\sum_w \max_\sigma v_\sigma[w]`$ — it
maxes *inside* each world, then averages, effectively using a different strategy per
indistinguishable world. That is **strategy fusion**. Carrying a vector for one line
and unioning (rather than component-maxing) at Max nodes is what enforces "one legal
strategy across all worlds."

## The recursion

Let $F(\text{node}, M)$ be the Pareto front, $M$ = remaining Max moves to search
(iterative deepening in $M$).

- **Leaf / horizon** ($M=0$ or terminal): double-dummy each still-possible world,
  giving one number per world, i.e. a single vector $g$; $F = \\{g\\}$.
- **Max node** (declarer to move): commit to a single move but keep every option
  open upward — union the children's fronts and drop dominated vectors:
  $$F = \mathrm{ND}\Big(\bigcup_m F_m\Big).$$
- **Min node** (defender to move): the informed defender drives each world to its
  worst value for declarer — componentwise minimum, over the cross product when a
  Max subtree returns several vectors:
  $$F_1 \otimes F_2 = \mathrm{ND}\big(\\{\min(x_1,x_2) : x_1 \in F_1,\ x_2 \in F_2\\}\big).$$
- **Root:** output $`\arg\max_m \max_{v \in F_m}\text{score}(v)`$.

Two decorations. `x` marks a world where the current move is impossible; it is
treated **optimistically as a potential 1** in dominance tests (it may still be a win
higher up), which is why `[1 x 0]` is not dominated by `[1 0 0]`. The `-` mark is a
proven 0 (**useless**) that can be conceded for free.

## Worked example 1 — two worlds (strategy fusion)

3NT, you need one more trick. A heart finesse and a spade finesse are available but
only **one** entry to dummy, so you take exactly one. The bidding says West holds
exactly one of the two missing kings. Worlds $`(w_1, w_2)`$, prior 1/2 each:

- $w_1$: ♥K West, ♠K East → heart finesse wins, spade finesse loses.
- $w_2$: ♠K West, ♥K East → spade finesse wins, heart finesse loses.

Legal strategies:

| strategy | vector over $`(w_1,w_2)`$ |
|---|---|
| $\sigma_H$ take heart finesse | `[1 0]` |
| $\sigma_S$ take spade finesse | `[0 1]` |

**PIMC.** In $w_1$ the double-dummy solver finds a winning line (heart finesse) → 1;
in $w_2$ it finds one (spade finesse) → 1; average = **1.0, "cold."** A lie: it fused
$\sigma_H$ in $w_1$ with $\sigma_S$ in $w_2$, a plan you cannot execute without
knowing the world.

**αμ.** The root is a Max node. Each move leads to a leaf:
$F_H = \\{[1\\,0]\\}$, $F_S = \\{[0\\,1]\\}$. Union and drop dominated:

$$F(a) = \mathrm{ND}\big(\\{[1\\,0]\\}\cup\\{[0\\,1]\\}\big) = \\{[1\\,0],\ [0\\,1]\\}.$$

Neither dominates the other, so both survive. Root value
$= \max(0.5, 0.5) = \textbf{0.5}$ — the truth. A front with two incomparable points is
the visible fingerprint of genuinely competing worlds.

## Worked example 2 — three worlds (Min node + early cut)

An explicit small tree with bridge flavour, built to mirror Figure 4 of
[Optimizing αμ](https://doi.org/10.48550/arXiv.2101.12639).
Three worlds, prior 1/3 each. Root $a$ is a Max node with two candidate lines.

**Line 1** searches out to a front of two vectors,

$$F_1 = \\{[1\\,1\\,0],\ [0\\,1\\,1]\\},$$

one sub-line bringing home $`\{w_1,w_2\}`$, another $`\{w_2,w_3\}`$; you cannot have all
three (a safety-play tradeoff). Best score so far $= 2/3$.

**Line 2** cashes a top card early and reaches node $c$, a **Min node** where a
defender must choose a discard. Optimistic starting estimate $[1\\,1\\,1]$. The
defender's discard is only available in $`w_2, w_3`$ (in $w_1$ they are forced — the
move is impossible, marked `x`) and it defends successfully in $w_3$, returning
$[x\\,1\\,0]$. Componentwise min over the evaluated worlds:

$$
w_1:\ x \Rightarrow \text{stays } 1,\qquad
w_2:\ \min(1,1)=1,\qquad
w_3:\ \min(1,0)=0
\quad\Rightarrow\quad c \to [1\\,1\\,0].
$$

**Early cut.** $c$'s front $\\{[1\\,1\\,0]\\}$ is dominated-or-equalled by
$[1\\,1\\,0]\in F_1$, and a Min node can only push its vectors *down* with more search,
never up. So Line 2 can never beat Line 1: stop searching it immediately
(the α cut of Algorithm 1 in *Optimizing αμ*, `candidate.front ≤ node.front`). The double-dummy evaluations
under the rest of $c$ are never paid for.

**Where non-locality lives.** Line 1's survivors $[1\\,1\\,0]$ and $[0\\,1\\,1]$ both
score $2/3$, so a scalar search would see a tie and might discard one. But they win
different worlds. If a defender move higher up later kills $w_1$, then $[0\\,1\\,1]$
(still winning $`w_2,w_3`$) is strictly better than $[1\\,1\\,0]$ (now only $w_2$). You
cannot know that at node $a$ — which is exactly why the front is carried whole rather
than collapsed to its average.

## Figure

![Worked αμ search trees for the two-world and three-world examples](diagrams/alpha-mu-worked-examples.svg)
