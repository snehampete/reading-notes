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

