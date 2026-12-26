# Belief Space

Declarer play bots typically use Perfect Information Monte Carlo (PIMC) to decide which card to play (Ginsberg 2001). The idea is to generate a set of layouts that are consistent with the bidding and play. This note outlines options for designing improved algorithms.

We will use the term belief space for the set of all layouts that we think are plausible. The name reflects what declarer believes the actual layout could be, or must be. Declarer may of course have got it all wrong. Psychic bids and deceptive play to fool the opponents do happen. They are among the many reasons bridge is such a fascinating game. 

Declarer will typically consider only layouts in which the contract can be made. Playing for a layout other than the actual one can still be good play. 

The discussion in this note focuses on scenarios where making the contract is clearly the primary objective. We do not consider matchpoint scoring, or IMP situations where extra undertricks can be expensive.

## Declarer play plan definition

A declarer play plan is a decision strategy $\pi$. It prescribes which card to play when declarer or dummy is in turn, given all available information. The defender's strategy will be denoted by $\delta$. Both defenders use the same strategy but feed different information into it to reach a decision. Strategies can be stochastic and $\pi\left(\cdot \mid a, b, c, \cdots \right)$ is the probability distribution. 

The set $\mathbf{C}$ are the cards yet to be played by the defenders, indexed by $a, b, c, \cdots$. The function $c_\pi\left(a,b,c, \cdots\right)$ returns the action prescribed by $\pi$ given the observed cards. It can happen that $c_\pi$ has to return two cards at a trick boundary. We use the computer science style notation $c_\pi\left(\right)$ for the first card to play. This note is restricted to deterministic declarer play strategies, but defender strategies may be stochastic. $c_\pi$ will be deterministic only when $\pi$ is.

The notation $(a, b, c \cdots \mid \pi)$ will be used for observing defender cards $a, b, c \cdots$ given declarer follows $\pi$. Whether the first card is played by declarer or a defender follows from the problem. For a full hand it will always be a defender, but for a partial problem it might be declarer or a defender. This notation is convenient as we don't have to write all declarer cards explicitly. The same side will, however, play two cards in a row at the end of each trick. This can be indicated by grouping cards: $(a, b,, c, (d,e), \cdots \mid \pi)$ and a double $,,$ indicates that declarer played two cards. As it happens we will not need to worry about this when deriving the results reported in this note.

## Describing a declarer play problem

Declarer play plans specify a sequence of actions that depend on what declarer observes. Declarer knows which cards the defenders could play next, but not which one they will play. Each card played by the opposition reduces the belief space. We write  $\mathbf{B}$ for the set of plausible layouts. A plain letter $B$ denotes an individual layout, indexed $i,j,k,\cdots$. We also need a probability distribution $P_\mathbf{B}$ over the possible layouts. The pair $\left\\{ \mathbf{C},  P_\mathbf{B} \right\\}$ describes the unknown part of the state completely since $P_{\mathbf{B}}$ has $\mathbf{B}$ as its explicit domain. The commonly known part of the state is identical in every layout of the belief space, and is suppressed from the notation. It consists of the auction, the player on lead, the tricks won so far and the cards played to the current trick. It still has to be carried forward to score the result.

Defenders are always adversarial, but  different defender models choose differently between cards. How this affects declarer's planning is discussed later, when we examine different defender models. Note that a defender can introduce a stochastic element by randomising their choice.

Declarer plays a card $c_\pi\left(\right)$ and then observes the card $C_a$ played by the defender in turn. This action induces a change

$$
\left \\{ \mathbf{C},  P_\mathbf{B} \right\\}\rightarrow \left\\{ \mathbf{C'}, P_\mathbf{B'} \right \\}
$$
 
The defender will play $C_a$ with probability $\delta \left(C_a \mid c_\pi\left(\right), B_i \right)$. The defender computes it from their belief space, given the information they have in layout $B_i$. It is non-zero if and only if the defender in turn holds $C_a$ in $B_i$, and the defender model rates $C_a$ optimal. The primed entities can be calculated as

$$
\begin{aligned}
\mathbf{C}' & = \mathbf{C} - \left \\{ C_a \right \\} \\
\mathbf{B}' & = \left \\{ B_i \in \mathbf{B}: \delta\left( C_a \mid c_\pi\left(\right), B_i \right) > 0 \right \\} \\
P_{\mathbf{B}'}\left ( B_i\right) &= \frac{\delta \left(C_a \mid c_\pi\left(\right), B_i \right) P_{\mathbf{B}}\left ( B_i\right)}{\delta \left(C_a \mid c_\pi\left(\right) \right)}
\end{aligned}
$$

Here $``\delta \left(C_a \mid c_\pi\left(\right) \right) = \sum_i{\delta \left(C_a \mid c_\pi\left(\right), B_i \right)P_{\mathbf{B}}\left ( B_i\right)}``$. Given a layout $B_i$, both declarer and defenders can deduce the contents of their opponents' $\mathbf{B}$. This requires that the inference rules and the defender model are common knowledge. This is the reason that declarer can calculate $\delta$. Most of the work in this note presumes perfect-information defenders. Such defenders know the actual layout, which collapses their belief space to $\left \\{ B_i \right \\}$. 

Declarer takes a series of decisions, each leading to a new state, but never knows the actual layout. Decision-making of this kind is known as a Partially Observable Markov Decision Process (POMDP). Converting to a belief space is the standard trick that turns a POMDP over hidden layouts into a belief MDP. Solving a POMDP is usually computationally intractable, but it is encouraging to be working within a class of problems that has an established literature.

## Defender models

The algorithms discussed in this note have been researched using perfect-information defender models. There is, as far as we know, no feasible algorithm for constructing a defender model that is optimal against $\pi$. Double-dummy defenders with heuristics, discussed below, are intended as a sufficient approximation.

A realistic defender model would be based on the defender's current belief about the cards held by partner and by declarer. That belief is refined by observing the actions of both, and by the partnership's agreements on leads and signals. Building such a model is a harder research task than modelling declarer play. It will have to wait until we know how to model declarer play.

### Double-dummy defenders with heuristics

Treating all cards that are double-dummy optimal as equivalent can be too pessimistic from a defender's point of view as it assumes declarer omniscience.

![deal](diagrams/deal-1783686538441.png)

South is declaring and plays the ace of spades. Double-dummy analysis treats the queen, seven and five as equivalent, because it excludes the possibility that declarer guesses the suit incorrectly.

The research in this note uses double-dummy defenders with heuristics. The heuristics select from a subset of double-dummy optimal cards to avoid the worst of these problems. They resemble "low in second seat", "high in third seat" and other defensive rules of thumb. When they are a good enough approximation of a perfect-information defender requires further research.

### Scanning declarer's belief space

Perfect-information defenders have access to the current layout as well as the information available to declarer and can thus deduce declarer's belief space. They can also deduce declarer's optimal plan $\pi$ for each possible card and can thus choose the card that minimises declarer's number of tricks. They may, however, choose a play that concedes declarer a chance of overtricks. In exchange they gain a greater probability that declarer misjudges the layout and fails to make the contract. Deceptive plays are discussed further below.

A subtle decision remains: whether to minimise declarer's tricks for the current layout or across the belief space. Both are approximations of what a realistic defender would do. Which of them makes the better adversarial model for building solid declarer-play algorithms requires further research.

### Deceptive plays

We shall define a deceptive play as an action expected, or even well known, to be non-optimal double-dummy on the actual layout. It gains value from what declarer does next. This requires that the defenders are aware of $\pi$. Deceptive plays targeted at the actual $\pi$ are therefore inexpressible if $\delta$ is independent of $\pi$. Defenders may still carry out some deceptive plays. These target some fixed declarer play plan $\pi_0$ that is deemed likely to be close to the actual plan. 

A classic example is a 4NT contract declared by my old friend Peter Gregorsson. West led the queen of hearts and dummy appeared with ♠T73 ♥8 ♦64 ♣AQJ9543. Declarer won the heart ace and, needing the club suit, led a small club from hand and called for the queen.

East, sitting over dummy with ♣K7 doubleton, ducked smoothly, and the queen won. Unfortunately for East, declarer had three rather than two small clubs. Declarer called for the ace and that was that, but Peter would probably have repeated the club finesse with only two small clubs.

A partial-information defender will try a deceptive play whenever it is optimal against declarer's actual plan $\pi$. The play can be optimal because it works in other layouts, whether or not it happens to work on the actual layout. Such a defender will never try a deceptive play when a standard play offers a higher probability of defeating the contract.

Opportunities to execute successful deceptive plays are in practice very rare. Existing declarer-play algorithms do not, to the author's knowledge, guard against them. We can thus reasonably expect to beat the existing declarer-play algorithms by optimising against defender models that exclude deceptive plays. These improved models would still be exploitable by defenders capable of deception, but the practical cost is expected to be small.

There is an asymmetry here that needs to be noted. Declarer may also choose to execute a deceptive play to boost the probability to make the contract, not worrying about extra undertricks. Declarer's deceptive plays can, however, never succeed against perfect-information defenders.

## Pruning the a priori belief space

Layouts that are already doomed before a single card is played can be removed. Removing them reduces the cost of calculating the probability that the contract makes. It requires that the probability of the contract being doomed before declarer plays a card is known.

$$
P_{\text{make}} = P(\text{make} \mid \text{not doomed}) \times P(\text{not doomed})
$$

This formula holds because $P(make \mid doomed)$ is zero by definition. Formally this should be doomed given $\delta$, but any method which is guaranteed to only remove doomed layouts is acceptable. Doomed layouts would in any case be removed later in the search, when they are marked as lost.

## Algorithms for Evaluating a Declarer Play Strategy

Brute force searching for an optimal declarer play strategy is not computationally feasible. Hence, these algorithms evaluate the likelihood that a given declarer play strategy will succeed. The idea is that working with strategies might make it possible to train a declarer agent to build a strategy from steps like draw trumps, take a finesse, set up a side suite etc. The libraries also support strategies that may return two or more cards to evaluate, they are called search strategies. Cazenave et al. use $\alpha\mu$ to search, and here it evaluates a strategy or a restricted search. 

### Replenished Belief Evaluation

This algorithm assumes local defender models, which introduces a Markov property for search nodes. Each observed card gives rise to a smaller problem of exactly the same character and $P_{make}$ can be evaluated recursively. See [replenished belief evaluation](replenished_belief_evaluation.md) for further details.

### $\alpha\mu$ Search

Each layout in the belief space is tagged as win or loss depending on whether declarer would make the contract given the declarer play plan. Defender nodes are min nodes and defender models are allowed to take the declarer play plan into account when choosing a card to play. They may choose a card that is not double dummy optimal, but wins against the actual declarer play plan. This non-locality (Frank and Basin 1998; Long et al. 2010) means that there is no Markov property even though the algorithm is still recursive. See [alpha mu search](alpha_mu.md) for further details.

## Possible Future Research

These algorithms evaluates the chance that a declarer play plan, or strategy, succeeds. My current thinking is that a library with examples strategies for draw trumps, take a finesse, take a double finesse, set up a suit etc could be used to train an agent to formulate declarer play strategies.

Martin Nygren, Maida Vale, January 2027

## Bibliography

- Tristan Cazenave, Veronique Ventos, The αµ Search Algorithm for the Game of Bridge. In Monte Carlo Search Workshop at IJCAI 2020. https://doi.org/10.48550/arXiv.1911.07960
- Tristan Cazenave, Swann Legras, Veronique Ventos, Optimizing αμ, arXiv:2101.12639, 2021. https://doi.org/10.48550/arXiv.2101.12639
- David Williams, Probability with Martingales, Cambridge University Press, ISBN 0-521-40605-6
- Junkang Li, Bruno Zanuttini, Veronique Ventos, Opponent-model search in games with incomplete information, Proceedings of the AAAI Conference on Artificial Intelligence, Vol. 38, No. 9, pp. 9840–9847, 2024. https://doi.org/10.1609/aaai.v38i9.28844
- Ian Frank and David Basin, A theoretical and empirical investigation of search in imperfect information games, Theoretical Computer Science 252(1–2), 2001, pp. 217–256. https://www.sciencedirect.com/science/article/pii/S0304397500000839
- Ian Frank and David Basin, Search in games with incomplete information: a case study using Bridge card play, Artificial Intelligence 100(1–2), 1998, pp. 87–123. https://www.sciencedirect.com/science/article/pii/S0004370297000829
- Jeffrey Long, Nathan R. Sturtevant, Michael Buro, Timothy Furtak, Understanding the Success of Perfect Information Monte Carlo Sampling in Game Tree Search, Proceedings of the Twenty-Fourth AAAI Conference on Artificial Intelligence (AAAI-10), 2010.
- Matthew L. Ginsberg, GIB: Imperfect Information in a Computationally Challenging Game, JAIR 14, 2001, pp. 303–358. https://arxiv.org/abs/1106.0669

This bibliography is intended as an introduction to the existing literature. It is not a complete list of the original work underpinning this note.
