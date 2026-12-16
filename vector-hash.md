---
layout: page
title: "Vector-HaSH: Attractors, memory and the problem of capacity"
permalink: /vector-hash/index.html
---
<script>
window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>

*Reading notes on Chandra, Sharma, Chaudhuri and Fiete, "Episodic and associative memory from spatial scaffolds in the hippocampus" (Nature, 2025). [DOI: 10.1038/s41586-024-08392-y](https://doi.org/10.1038/s41586-024-08392-y).*


## Unit 1. The problem of memory: Attractors, stability and capacity

To see what Vector-HaSH is trying to fix, it helps to start with the Hopfield network, the classical model of associative memory. The question underneath it is where a memory is stored, and what it means for a network to retrieve one.

### 1.1 A memory is not a file

Take a network of neurons whose activity evolves through the interactions between them. Each neuron sums the signals it receives from the others and updates its own state accordingly.

In a Hopfield network these interactions are set by a weight matrix $$W$$. Learning a collection of patterns means adjusting the weights so that those patterns become stable configurations of the network. Three things are worth keeping apart:

- The **weights** hold the learned information and set the dynamics.
- The **activity pattern** is the configuration the network settles into.
- The **dynamics** determine how the network moves between configurations.

So a memory is not kept as a separate image or file. It is a stable configuration that the learned connections make possible.

### 1.2 From neural activity to attractors

Consider $$N$$ binary neurons, with the state of neuron $$i$$ given by

$$
s_i\in\{-1,+1\}.
$$

The two values can be read as inactive and active. The input to neuron $$i$$ depends on the activity of the others:

$$
h_i=\sum_{j=1}^{N}W_{ij}s_j-\theta_i,
$$

where:

- $$W_{ij}$$ is the connection strength from neuron $$j$$ to neuron $$i$$.
- $$s_j$$ is the current state of neuron $$j$$.
- $$\theta_i$$ is the activation threshold.
- $$h_i$$ is the net input received by neuron $$i$$.

The update rule is

$$
s_i(t+1)=
\begin{cases}
+1, & h_i(t)>0,\\
-1, & h_i(t)<0.
\end{cases}
$$

A positive net input makes the neuron active and a negative one makes it inactive. The case $$h_i=0$$ needs a separate convention. In the standard Hopfield model the updates are asynchronous: one neuron is updated at a time, using the current states of all the others.

If the network has learned a pattern and is initialised with exactly that pattern, its activity can stay unchanged under further updates. This is a **fixed point** of the dynamics. The network can also return to the same configuration from a slightly corrupted version of the pattern, which is what makes the fixed point an **attractor**: a state (or, in more general dynamical systems, a set of states) that nearby trajectories flow towards. The set of initial states that end up at a given attractor is its **basin of attraction**.

A landscape of valleys is the usual picture. The bottom of a valley is the attractor, and the surrounding slope is its basin. A noisy or partial cue is enough for retrieval as long as it starts inside the basin of the right attractor.

The network never has to rebuild the pattern from scratch. Its own dynamics carry it to a configuration it has already learned, so retrieval is a dynamical process rather than a lookup.

### 1.3 Why does the network settle into stable states?

An energy function makes this more concrete. For symmetric weights,

$$
W_{ij}=W_{ji},
$$

and no self-connections,

$$
W_{ii}=0,
$$

the energy of a configuration is

$$
E(\mathbf{s})=
-\frac{1}{2}
\sum_{i,j}W_{ij}s_is_j
+\sum_i\theta_i s_i.
$$

Here $$\mathbf{s}$$ is the full activity pattern, $$W_{ij}$$ the interaction between neurons, and $$\theta_i$$ the threshold of neuron $$i$$.

Under asynchronous updates, flipping a neuron according to its activation rule never increases $$E$$. The network therefore slides towards local minima of the energy landscape, meaning configurations whose neighbours all have higher energy. These minima are the stable states. A small perturbation can push the network off a minimum, but if it stays inside the basin the dynamics bring it back.

The energy is a mathematical description of the dynamics. It does not mean the network is minimising thermodynamic energy the way a physical system at thermal equilibrium would. What matters is that stability and retrieval both follow from the interactions encoded in the weights.

### 1.4 The problem: What happens when we store too many memories?

The picture so far is tidy: learn a pattern, create an attractor, retrieve it from a noisy cue. The catch is that one weight matrix has to carry both the attractor landscape and every stored pattern.

Take the standard Hebbian rule. Suppose the network is trained on $$P$$ patterns,

$$
\boldsymbol{\xi}^{1},
\boldsymbol{\xi}^{2},
\ldots,
\boldsymbol{\xi}^{P},
$$

each with $$N$$ binary components. The usual Hebbian weights are

$$
W_{ij}=
\frac{1}{N}
\sum_{\mu=1}^{P}
\xi_i^\mu\xi_j^\mu,
\qquad i\neq j,
$$

with $$W_{ii}=0$$. In this expression:

- $$P$$ is the number of stored patterns.
- $$N$$ is the number of neurons.
- $$\xi_i^\mu$$ is the state of neuron $$i$$ in the $$\mu$$-th stored pattern.
- $$\mu$$ indexes the patterns.

Every pattern adds its contribution to the same matrix. When the network is shown a stored pattern, its own term in the input stabilises that pattern, but the terms from all the other patterns are present too. This interference is called **crosstalk**, and it grows as more patterns are stored. Past some point the network can no longer retrieve all of them reliably.

### 1.5 The memory cliff

For the standard Hopfield model with random, uncorrelated binary patterns, the critical capacity scales roughly as

$$
P_{\mathrm{c}}\approx 0.138N.
$$

Here $$P_{\mathrm{c}}$$ is the critical number of reliably stored patterns and $$N$$ is the number of neurons. This holds under the usual large-$$N$$ and retrieval assumptions. It is not a general capacity formula for every attractor network.

The notable part is the behaviour near the limit. Performance does not degrade gradually with each added pattern. Retrieval stays reliable up to the critical loading and then fails sharply once the network crosses it. This is the **memory cliff**.

The cause is not simply that the network runs out of room. The same connections are being asked to do three interdependent jobs:

1. Encode the stored patterns.
2. Establish stable attractors for those patterns.
3. Preserve the dynamics that let corrupted cues recover the right memory.

As patterns accumulate, these demands start to conflict. Storing more information changes the very structure that is needed to retrieve it.

### 1.6 The architectural question: Can these two jobs be separated?

This is what motivates Vector-HaSH. If the network didn't have to rebuild its error-correcting structure every time it learned something, the interference problem would look different. Vector-HaSH splits the work between two components.

**1. The fixed spatial scaffold.** A structured grid-cell–hippocampal circuit generates a set of stable internal states. Its connectivity is fixed and does not change as new sensory memories are acquired. These states are what memories get attached to.

**2. Plastic sensory associations.** A separate set of connections links sensory representations to hippocampal states. These change with learning, so new sensory input can be associated with existing scaffold states.

| Component | Responsibility | Connectivity |
|---|---|---|
| Spatial scaffold | Generates and maintains stable internal states | Fixed |
| Sensory associations | Associates sensory content with scaffold states | Plastic |

Here "plastic" only means that connection strengths can change through learning, not that neurons rearrange themselves physically with each new memory.

The point is that the same plastic connections no longer have to maintain the attractor landscape and also encode every new sensory memory. The scaffold supplies the addresses, and the plastic connections attach content to them. An address is not the memory itself, and this distinction matters throughout the paper.

None of this means unlimited storage. The sensory associations still have finite capacity, and retrieval quality still degrades as more memories are learned. What changes is that this degradation need not damage the scaffold underneath.

### 1.7 A question to carry forward

Suppose the network receives a corrupted activity pattern. How does it know the pattern is wrong? It doesn't compare the input against a database of valid memories, and it doesn't compute an explicit error. If the input lies inside the basin of a stable attractor, the dynamics carry it to that attractor, and the network never has to register that anything was wrong.

This will matter when we get to the fixed scaffold. The next question is how a structured circuit can generate an enormous number of stable, recoverable states in the first place, which leads to grid cells.

## Unit 2. Building the scaffold: Grid cells, modules and an enormous address space

Unit 1 set up the architectural split: a fixed scaffold provides stable states, and plastic connections attach sensory content to them. The open question is where the scaffold gets its very large set of addresses. The answer starts with grid cells. Their representation has a mathematical structure that lets several small modules combine into an enormous state space, and this is the foundation of the Vector-HaSH scaffold.

### 2.1 Grid cells: A representation with structure

Grid cells are found in the entorhinal cortex. As an animal moves through an environment, a single grid cell fires at multiple locations arranged in a repeating hexagonal pattern. A place cell, by contrast, tends to respond at one particular location. Grid cells differ in their spatial phase, orientation and grid scale.

What matters here is the periodicity. A grid-cell population doesn't assign an arbitrary label to each location. Its activity follows a structured spatial code, and the authors exploit that structure to build the scaffold.

### 2.2 Multiple grid modules

Grid cells are organised into modules. Cells within a module share a grid period, and different modules have different periods. Let $$M$$ be the number of modules. The $$i$$-th module can be in one of $$K_i$$ discrete states. These states are not arbitrary labels: they sit on a two-dimensional periodic state space, which the authors describe as a **torus**.

### 2.3 Why a torus?

The idea is simpler than the name. For a one-dimensional periodic coordinate, moving through the full range brings you back to the start:

$$
x\equiv x+L,
$$

where $$L$$ is the period. The endpoints are identified, so there is no boundary where the coordinate stops, and a circle is the natural geometry. Two independent periodic coordinates together give the topology of a two-dimensional torus, which here is the periodic space of possible phases for a grid module.

The torus is bookkeeping for periodicity. It isn't the memory mechanism, and it doesn't mean the animal is moving around a doughnut. All that matters is that each module has a structured set of possible states.

### 2.4 The combinatorial trick: Combining modules

Take three independent modules with 4, 5 and 6 possible states. A full grid representation picks one state from each module, so the total number of combinations is

$$
K_{\mathrm{total}}=4\times5\times6=120.
$$

The counts multiply because any state of one module can coexist with any state of the others. For $$M$$ modules with $$K_i$$ states each,

$$
K_{\mathrm{total}}=\prod_{i=1}^{M}K_i.
$$

If the modules all have roughly the same number of states, $$K_i\approx K$$, this becomes

$$
K_{\mathrm{total}}\approx K^M.
$$

The number of combined states grows exponentially with the number of modules. Nothing requires one huge module with an astronomical number of individually assigned states. Several smaller structured state spaces are combined, and the multiplication is where the large address space comes from.

### 2.5 A small network, an enormous number of addresses

The paper gives a striking example. With

$$
M=10
$$

grid modules, each having

$$
K=10^2
$$

possible states, the total number of combined grid states is about

$$
K^M=(10^2)^{10}=10^{20}.
$$

The authors estimate that this can yield roughly $$10^{20}$$ scaffold attractors using only about $$10^3$$ combined grid and hippocampal neurons. So the number of possible states is a separate quantity from the number of neurons needed to represent them.

This only shows that the combinations exist mathematically. It doesn't yet show that they are stable, which is the harder question.

### 2.6 Having an address is not enough: Making every address an attractor

As in Unit 1, a possible state is not automatically a stable one. For the scaffold to correct errors, its valid addresses have to behave as attractors. Otherwise a noisy state could drift into some other configuration instead of recovering the intended address.

The authors build a grid–hippocampal circuit to achieve this. It has two populations:

1. **Grid cells**, which provide the structured states generated by the grid modules.
2. **Hippocampal cells**, which receive projections from the grid population and give a corresponding representation of the combined grid state.

The two directions of connectivity are set up differently.

**Grid → Hippocampus.** Grid cells project to hippocampal cells through random, fixed weights. This is a high-rank random projection, so different grid states map to different hippocampal activity patterns.

**Hippocampus → Grid.** The return connections are learned with a Hebb-like associative rule. Their role is to reinforce the match between a hippocampal state and the grid state that produced it.

The resulting grid–hippocampal circuit is the fixed scaffold. The hippocampal representation is not an independently assigned memory label. It is tied to the structured grid state through the circuit's connectivity.

### 2.7 The crucial condition: Enough hippocampal neurons

There is an apparent problem. The number of possible grid states is huge and the hippocampal population is much smaller, so how can the hippocampus distinguish and support all of them?

The authors show there is a minimum hippocampal size, $$N_h^*$$, above which all the grid states can be stable fixed points of the scaffold. This minimum scales linearly with the number of grid modules,

$$
N_h^*\propto M,
$$

and is nearly independent of the grid periodicity. The number of grid states grows exponentially in $$M$$ while the required hippocampal population grows only linearly, so exponentially many stable states do not need exponentially many neurons. This does not mean each state gets its own hippocampal neuron. The circuit uses the structured correspondence between grid states and hippocampal activity to support far more attractors than there are hippocampal neurons. It is one of the central mathematical results of the scaffold construction.

### 2.8 The network does not need an error detector

Back to the question from Unit 1. The scaffold doesn't compare its activity against a list of valid addresses. The grid–hippocampal dynamics do the correcting themselves:

1. A valid grid state produces a corresponding hippocampal state.
2. Noise perturbs the hippocampal activity.
3. The perturbed hippocampal state drives activity back into the grid population.
4. The grid dynamics and return connections reinforce the appropriate grid state.
5. The matching hippocampal representation is recovered.

No error needs to be recognised first. If the perturbed state is within the basin of the correct attractor, the dynamics restore it. The authors add noise to hippocampal states and measure how often the original attractor is recovered, and find robust correction even for substantial perturbations. The correction has limits, though: once the perturbation is large enough, the probability of returning to the correct attractor falls.

### 2.9 Most possible neural states are not attractors

Not every arbitrary pattern of neural activity is a valid memory address. The scaffold has a specific set of stable fixed points generated by its grid–hippocampal structure, and other configurations aren't necessarily stable. The state space contains the possible configurations, while the attractors are the ones the dynamics actually stabilise.

The authors also derive that their idealised scaffold has no spurious fixed points or attractors, and that its basins are convex and essentially identical. So the scaffold doesn't just have a large number of stable states; it has them with a clean error-correcting structure. This is a much stronger claim than large representational capacity.

### 2.10 We do not need to visit every state

Figure 2 contains another result. With about $$K^M$$ possible attractors, one might expect the system to have to experience each of them before it can stabilise them, which would defeat much of the purpose of the architecture. The authors instead show **strong generalization**: associatively learning a relatively small, contiguous sequence of grid states stabilises an exponentially larger collection of states.

The number of states that must be visited scales as

$$
O(MK_{\max}),
$$

where:

- $$M$$ is the number of grid modules.
- $$K_{\max}$$ is the number of states in the largest module.

The total number of possible states scales as

$$
O(K^M).
$$

The gap is enormous. A small amount of experience is enough to set up the associations the full scaffold needs. This isn't memorisation of every state. The generalisation comes from the structured relationships between neighbouring grid states and from how the modules combine.

The authors also test what happens when that structure is broken. Replacing the grid states with random patterns of matched sparsity causes a substantial loss of generalisation, and visiting states in random order weakens the effect as well. The geometry and organisation of the representation matter, and the same number of arbitrary patterns is not enough. The scaffold generalises because its states are structured, not because it has memorised a huge list of combinations.

### 2.11 Takeaways

1. **Grid modules provide structured state spaces.** Each module has multiple periodic states.
2. **Combining modules gives exponential capacity.** The total number of combinations scales approximately as $$K^M$$.
3. **The hippocampus helps turn these combinations into attractors.** Fixed grid-to-hippocampus projections and learned return connections establish stable correspondences.
4. **Attractor stability enables error correction.** The dynamics recover perturbed states without an explicit error detector.
5. **Strong generalization avoids exhaustive learning.** A small, structured set of experiences can stabilise an enormous number of scaffold states.

The scaffold provides addresses, not the sensory memories stored at them. We now have a way to generate a huge set of stable, recoverable internal states. What remains is how an arbitrary sensory pattern gets associated with a scaffold address and retrieved later from a corrupted cue, which is the subject of heteroassociation and content-addressable memory.
