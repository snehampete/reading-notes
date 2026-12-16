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

Before looking at the architecture of Vector-HaSH, it helps to understand the problem it is trying to solve. A useful starting point is the Hopfield network, a classical model of associative memory.

The central question is deceptively simple:

**Where is a memory stored, and what does it mean for a network to retrieve it?**

### 1.1 A memory is not a file

Consider a network of neurons whose activity changes according to the interactions between them. Each neuron receives signals from other neurons, combines them, and updates its own state.

In a Hopfield network, the connection strengths between neurons determine how the network evolves. These connections are represented by a weight matrix $W$.

When a collection of patterns is learned, the weights are modified so that particular patterns become stable configurations of the network.

This is an important distinction:

- The **weights** encode the learned information and determine the network's dynamics.
- The **activity pattern** is the configuration the network can settle into.
- The **dynamics** determine how the network moves between configurations.

A memory is therefore not stored as a separate image or file. It is represented by a stable configuration made possible by the learned connections.

### 1.2 From neural activity to attractors

Consider a network of $N$ binary neurons. Let the state of neuron $i$ be

$$
s_i\in\{-1,+1\}.
$$

The neuron can occupy one of two states, which we can interpret as inactive and active.

Its input is determined by the activity of the other neurons:

$$
h_i=\sum_{j=1}^{N}W_{ij}s_j-\theta_i,
$$

where:

- $W_{ij}$ is the connection strength from neuron $j$ to neuron $i$.
- $s_j$ is the current state of neuron $j$.
- $\theta_i$ is the activation threshold.
- $h_i$ is the net input received by neuron $i$.

The neuron updates its state according to

$$
s_i(t+1)=
\begin{cases}
+1, & h_i(t)>0,\\
-1, & h_i(t)<0.
\end{cases}
$$

In other words, a positive net input makes the neuron active, while a negative net input makes it inactive. At exactly zero input, the update convention must be specified separately.

For the standard Hopfield model, neurons are updated asynchronously: one neuron is updated at a time, using the current states of the others.

Now imagine that the network has learned a particular pattern. If we initialise the network with exactly that pattern, the activity may remain unchanged under subsequent updates.

Such a configuration is a **fixed point** of the dynamics.

More interestingly, the network may also recover the same configuration when it starts from a slightly corrupted version of the pattern.

This brings us to the concept of an **attractor**.

An attractor is a state, or in more general dynamical systems a set of states, towards which nearby trajectories evolve.

For a Hopfield network, a stable stored pattern acts as an attractor.

The collection of initial states that eventually converge to a particular attractor is called its **basin of attraction**.

Think of a landscape containing several valleys. Each valley has a bottom, and the surrounding region determines which bottom a moving object eventually reaches.

The bottom is the attractor. The surrounding valley is its basin of attraction.

A noisy or incomplete memory cue can therefore be sufficient for retrieval, provided it begins within the basin of the correct attractor.

**The network does not need to reconstruct the entire pattern from scratch. Its own dynamics guide it towards a previously learned stable configuration.**

This is the first important conceptual shift: memory retrieval is a dynamical process.

### 1.3 Why does the network settle into stable states?

The attractor interpretation becomes more concrete when we introduce an energy function.

For a standard Hopfield network with symmetric weights,

$$
W_{ij}=W_{ji},
$$

and no self-connections,

$$
W_{ii}=0,
$$

we can define the energy of a network configuration as

$$
E(\mathbf{s})=
-\frac{1}{2}
\sum_{i,j}W_{ij}s_is_j
+\sum_i\theta_i s_i.
$$

Here:

- $\mathbf{s}$ represents the complete activity pattern of the network.
- $W_{ij}$ represents the interaction between neurons.
- $\theta_i$ represents the threshold of neuron $i$.

The energy is a mathematical quantity associated with the current configuration of the network.

Under asynchronous updates, changing the state of a neuron according to its activation rule cannot increase this energy. Consequently, the network moves towards configurations corresponding to local minima of the energy landscape.

A local minimum is a configuration whose nearby alternatives have higher energy.

These minima provide the stable states of the network.

A small perturbation may move the network away from a minimum, but if the resulting configuration remains inside its basin of attraction, the dynamics can bring it back.

A useful distinction: this energy function is a mathematical description of the network's dynamics. It does not mean that the network is literally minimising thermodynamic energy in the same sense as a physical system in thermal equilibrium.

The important result is that stability and retrieval emerge from the interactions encoded in the weights.

### 1.4 The problem: What happens when we store too many memories?

So far, the architecture sounds rather elegant.

Learn a pattern, establish a stable attractor, and retrieve it using an incomplete or noisy cue.

But there is a limitation.

The same weight matrix is responsible for establishing the attractor landscape and encoding all the patterns that the network must remember.

To see why this becomes problematic, consider the standard Hebbian learning rule.

Suppose the network is trained on $P$ patterns,

$$
\boldsymbol{\xi}^{1},
\boldsymbol{\xi}^{2},
\ldots,
\boldsymbol{\xi}^{P},
$$

where each pattern contains $N$ binary components.

A conventional Hebbian prescription for the weights is

$$
W_{ij}=
\frac{1}{N}
\sum_{\mu=1}^{P}
\xi_i^\mu\xi_j^\mu,
\qquad i\neq j,
$$

with $W_{ii}=0$.

Here:

- $P$ is the number of stored patterns.
- $N$ is the number of neurons.
- $\xi_i^\mu$ denotes the state of neuron $i$ in the $\mu$-th stored pattern.
- $\mu$ indexes the different patterns.

The contribution of every learned pattern is added to the same connection matrix.

This is where interference enters.

When the network is presented with one of its stored patterns, the corresponding contribution to the input helps stabilise that pattern. However, the contributions from all the other stored patterns are also present.

These unwanted contributions act as interference, often called **crosstalk**.

As the number of stored patterns increases, this interference becomes more significant.

Eventually, the network can no longer reliably distinguish and retrieve all the patterns it was trained on.

### 1.5 The memory cliff

For the standard Hopfield model with random, uncorrelated binary patterns, the critical storage capacity scales approximately as

$$
P_{\mathrm{c}}\approx 0.138N.
$$

Here:

- $P_{\mathrm{c}}$ is the critical number of patterns that can be reliably stored.
- $N$ is the number of neurons.

This result applies under the usual large-network and retrieval assumptions; it is not a universal capacity formula for every attractor network.

The important observation is what happens near the capacity limit.

The network does not necessarily become slightly worse with every additional pattern. As the loading approaches and crosses its critical regime, reliable retrieval can deteriorate sharply.

This is the **memory cliff**.

A useful way to visualise it:

$$
\text{Reliable}
\rightarrow
\text{Reliable}
\rightarrow
\text{Reliable}
\rightarrow
\text{Retrieval failure}.
$$

The problem is not simply that the network has run out of physical space to store information.

It is that the same connections are being asked to perform several interdependent tasks:

1. Encode the stored patterns.
2. Establish stable attractors corresponding to those patterns.
3. Preserve the dynamics that allow corrupted cues to recover the correct memories.

As more patterns are added, the requirements begin to interfere with one another.

**The fundamental difficulty is that storing more information also changes the very structure responsible for retrieving it.**

### 1.6 The architectural question: Can these two jobs be separated?

This is the motivation behind Vector-HaSH.

What if the network did not need to construct its error-correcting structure every time it learned a new memory?

Instead of using the same plastic connections to establish stable states and store sensory information, Vector-HaSH separates these responsibilities.

It introduces two conceptually distinct components.

**1. The fixed spatial scaffold**

A structured grid-cell–hippocampal circuit generates a collection of stable internal states.

Its connectivity is fixed rather than continually modified as new sensory memories are acquired.

The scaffold provides the stable states onto which memories can be associated.

**2. Plastic sensory associations**

A separate set of connections associates sensory representations with hippocampal states.

These connections change through learning, allowing new sensory information to be associated with existing scaffold states.

The distinction can be summarised as follows:

| Component | Responsibility | Connectivity |
|---|---|---|
| Spatial scaffold | Generates and maintains stable internal states | Fixed |
| Sensory associations | Associates sensory content with scaffold states | Plastic |

Here, *plastic* simply means that the connection strengths can change through learning. It does not imply that neurons must physically rearrange themselves whenever a new memory is acquired.

The central idea is that the system no longer needs the same plastic connections to both maintain its attractor landscape and encode every new sensory memory.

The scaffold supplies the addresses; the plastic connections attach content to those addresses.

**An address is not the memory itself.**

This distinction will become increasingly important throughout the paper.

The separation does not imply unlimited storage. The sensory associations still have finite capacity, and their retrieval quality can deteriorate as more memories are learned.

What changes is that this degradation need not destroy the underlying structure of the scaffold.

### 1.7 A question to carry forward

There is one particularly interesting consequence of thinking about memory as an attractor.

Suppose the network receives a corrupted activity pattern.

**How does it know that the pattern is wrong?**

Does it compare the incoming activity against a database of valid memories? Does it explicitly calculate an error and correct it?

No.

An attractor network does not need an explicit error detector. If the incoming state lies within the basin of a stable attractor, the network dynamics naturally drive it towards that attractor.

The network does not have to recognise that it has made a mistake. Its dynamics determine where it settles.

This distinction will become central when we examine the fixed scaffold.

**The next question is no longer simply how many states a network can represent. It is how a structured circuit can generate an enormous collection of stable, recoverable states in the first place.**

That takes us to grid cells.

## 2. Building the scaffold: Grid cells, modules and an enormous address space

Unit 1 introduced the architectural separation: a fixed scaffold provides stable states, while plastic connections attach sensory content to them.

But where does this scaffold get its enormous collection of addresses?

The answer begins with grid cells.

The interesting part is not simply that the brain contains neurons involved in spatial navigation. It is that their representation has a mathematical structure that allows several relatively small modules to combine into an enormous state space.

This is the foundation of the Vector-HaSH scaffold.

### 2.1 Grid cells: A representation with structure

Grid cells are neurons found in the entorhinal cortex. As an animal moves through an environment, an individual grid cell becomes active at multiple locations arranged in a repeating hexagonal pattern.

Unlike a place cell, which tends to respond to a particular location, a grid cell has multiple firing fields distributed periodically across space.

Different grid cells can have different spatial phases, orientations and grid scales.

The important feature for this paper is the periodicity of their activity.

A grid-cell population does not simply assign an arbitrary label to every location. Its activity changes according to a structured spatial representation.

The authors exploit this structure to construct an internal scaffold.

### 2.2 Multiple grid modules

Grid cells are organised into multiple modules. Cells belonging to the same module share a common grid periodicity, while different modules have different spatial periods.

Let the number of modules be $M$.

The $i$-th module can occupy one of $K_i$ possible discrete states.

An important detail: these states are not arbitrary labels. They are organised on a two-dimensional periodic state space, which the authors describe using a **torus**.

### 2.3 Why a torus?

The word sounds more complicated than the underlying idea.

Consider a one-dimensional periodic coordinate. If we move through its entire range, we return to the starting point.

Mathematically, we can write

$$
x\equiv x+L,
$$

where $L$ is the period.

The endpoints are identified. There is no artificial boundary at which the coordinate suddenly stops.

A circle is the natural geometric representation of this arrangement.

Now consider two independent periodic coordinates. Their combined state space has the topology of a two-dimensional torus.

For the grid-cell modules in the model, this gives a periodic two-dimensional space of possible phases.

The torus is useful mathematical bookkeeping for periodicity. It is not the main memory mechanism, nor does it mean that the animal is physically moving around a doughnut.

The important point is that each module has a structured collection of possible states.

### 2.4 The combinatorial trick: Combining modules

Now comes the interesting part.

Suppose we have three independent modules:

- Module 1 has 4 possible states.
- Module 2 has 5 possible states.
- Module 3 has 6 possible states.

The complete grid representation is specified by choosing one state from each module.

The total number of possible combinations is therefore

$$
K_{\mathrm{total}}=4\times5\times6=120.
$$

Why multiplication?

Because every possible state of one module can coexist with every possible state of the other modules.

For $M$ modules with different numbers of possible states,

$$
K_{\mathrm{total}}=\prod_{i=1}^{M}K_i.
$$

If the modules have approximately the same number of states, $K_i\approx K$, this becomes

$$
K_{\mathrm{total}}\approx K^M.
$$

This is an exponential increase in the number of possible combined states as the number of modules increases.

Notice what happened.

We did not need one enormous module containing an astronomical number of individually assigned states.

We combined several smaller, structured state spaces.

**The multiplication of possibilities is the source of the enormous address space.**

### 2.5 A small network, an enormous number of addresses

The paper gives a particularly striking example.

Suppose there are

$$
M=10
$$

grid modules, each with

$$
K=10^2
$$

possible states.

The total number of combined grid states is approximately

$$
K^M=(10^2)^{10}=10^{20}.
$$

That is an enormous number of possible addresses.

The authors estimate that this configuration can generate approximately $10^{20}$ scaffold attractors using only around $10^3$ combined grid and hippocampal neurons.

This is the important distinction:

**The number of possible states is not the same as the number of neurons needed to represent them.**

A relatively small number of modules can generate an enormous number of combinations.

However, we have only established that these combinations exist mathematically.

We have not yet established that they are stable.

And that is a much more important question.

### 2.6 Having an address is not enough: Making every address an attractor

Recall the distinction from Unit 1.

A possible state is not automatically a stable state.

If we want the scaffold to perform error correction, its valid addresses must actually behave as attractors.

Otherwise, a noisy state could simply wander into some other configuration instead of recovering the intended address.

The authors construct a grid–hippocampal circuit to solve this problem.

There are two populations:

1. **Grid cells:** These provide the structured states generated by the multiple grid modules.
2. **Hippocampal cells:** These receive projections from the grid population and provide a corresponding representation of the combined grid state.

The connectivity is deliberately asymmetric in how it is established.

**Grid → Hippocampus**

The grid cells project to hippocampal cells through random, fixed weights.

This is a high-rank random projection: different grid states are mapped into different hippocampal activity patterns.

**Hippocampus → Grid**

The return connections are established through Hebb-like associative learning.

Their purpose is to reinforce the correspondence between a hippocampal state and the grid state that produced it.

The resulting grid–hippocampal circuit is the fixed scaffold.

The hippocampal representation is therefore not an independently assigned memory label. It is linked to the structured grid state through the connectivity of the circuit.

### 2.7 The crucial condition: Enough hippocampal neurons

There is a potential problem.

We have an enormous number of possible grid states, but a much smaller hippocampal population.

How can the hippocampus distinguish and support all these states?

The authors show that there is a minimum hippocampal size, denoted by $N_h^*$, above which all the grid states can become stable fixed points of the scaffold.

The striking result is that this minimum size scales linearly with the number of grid modules:

$$
N_h^*\propto M.
$$

It is also nearly independent of the grid periodicity.

This is important because the number of possible grid states grows exponentially with $M$, while the required hippocampal population grows only linearly with $M$.

The result is not that every possible state requires its own hippocampal neuron.

The circuit uses the structured correspondence between grid states and hippocampal activity to support many more attractors than there are hippocampal neurons.

**Exponential growth in the number of stable states does not require exponential growth in the number of neurons.**

This is one of the central mathematical results of the scaffold construction.

### 2.8 The network does not need an error detector

Now return to the question from Unit 1:

How does the network know that its current state is wrong?

The scaffold does not explicitly compare its activity against a database of valid addresses.

Instead, the grid–hippocampal dynamics themselves perform the correction.

Consider the retrieval process:

1. A valid grid state produces a corresponding hippocampal state.
2. Noise perturbs the hippocampal activity.
3. The perturbed hippocampal state drives activity back into the grid population.
4. The grid dynamics and return connections reinforce the appropriate grid state.
5. The corresponding hippocampal representation is recovered.

The important thing is that the system does not need to recognise an error before correcting it.

If the perturbed state lies within the basin of the correct attractor, the dynamics naturally bring it back.

The authors demonstrate this using noise added to hippocampal states and measure the probability of recovering the original attractor.

Their numerical results show robust correction even for substantial perturbations.

There is an important qualification: error correction is not unlimited. If perturbations become sufficiently large, the probability of returning to the correct attractor decreases.

### 2.9 Most possible neural states are not attractors

This is an important distinction.

We should not imagine that every arbitrary pattern of neural activity corresponds to a valid memory address.

The scaffold has a particular collection of stable fixed points generated by its grid–hippocampal structure.

Other activity configurations are not necessarily stable.

This is why the distinction between a state space and an attractor landscape matters.

The state space contains possible configurations.

The attractors are the configurations that the dynamics actually stabilise.

The authors go further: they derive that their idealised scaffold has no spurious fixed points or attractors. Its attractor basins are convex and essentially identical.

In other words, the scaffold does not merely produce a huge number of stable states. It produces them with a particularly clean error-correcting structure.

This is much stronger than simply claiming a large representational capacity.

### 2.10 A surprising result: We do not need to visit every state

There is another result in Figure 2 that deserves attention.

If the scaffold has approximately $K^M$ possible attractors, one might expect that the system must experience all of them individually before it can stabilise them.

That would defeat much of the purpose of the architecture.

But the authors demonstrate **strong generalization**.

They show that associatively learning a relatively small, contiguous sequence of grid states can stabilise an exponentially larger collection of states.

The number of states that need to be visited scales as

$$
O(MK_{\max}),
$$

where:

- $M$ is the number of grid modules.
- $K_{\max}$ is the number of states in the largest module.

Compare this with the total number of possible states:

$$
O(K^M).
$$

The difference is enormous.

A relatively small amount of experience can establish the associations needed for the full scaffold to work.

This is not ordinary memorisation of every possible state.

The generalisation comes from the structured relationships between neighbouring grid states and the way the modules combine.

The authors also test what happens when this structure is disrupted.

Replacing the structured grid states with random patterns of matched sparsity causes a substantial loss of generalisation. Visiting states in random order also reduces the effect.

So the geometry and organisation of the representation matter. Having the same number of arbitrary patterns is not enough.

**The scaffold generalises because its states are structured, not because it has simply memorised a huge list of combinations.**

### 2.11 What we should take away

There are several separate ideas here, and it is worth keeping them distinct.

1. **Grid modules provide structured state spaces.** Each module has multiple periodic states.
2. **Combining modules produces exponential capacity.** The total number of combinations scales approximately as $K^M$.
3. **The hippocampus helps turn these combinations into attractors.** Fixed grid-to-hippocampus projections and learned return connections establish stable correspondences.
4. **Attractor stability enables error correction.** The dynamics recover perturbed states without an explicit error detector.
5. **Strong generalization avoids exhaustive learning.** A small, structured set of experiences can stabilise an enormous number of scaffold states.

One distinction is especially important:

**The scaffold provides addresses, not the sensory memories stored at those addresses.**

We now have a mechanism capable of generating an enormous collection of stable, recoverable internal states.

But what happens when we actually attach information to them?

That is the next problem: how do we associate an arbitrary sensory pattern with a scaffold address, and retrieve it later from a corrupted cue?

That takes us to heteroassociation and content-addressable memory.

