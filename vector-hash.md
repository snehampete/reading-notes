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


## 1. The problem of memory: Attractors, stability and capacity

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

## 2. Building the scaffold: Grid cells, modules and an enormous address space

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

## Unit 3. Heteroassociation: Separating the address from the content

Unit 2 showed how the grid–hippocampal scaffold generates a huge set of stable, recoverable states. What it doesn't give us is any content. The scaffold supplies an address, but nothing about it says which sensory information belongs there. The remaining problem is how to attach an arbitrary input to one of these addresses and retrieve it later from a corrupted version of that input. This is **heteroassociation**.

### 3.1 Autoassociation versus heteroassociation

There are two ways to associate neural activity. **Autoassociation** ties a pattern to itself: a Hopfield network learns a pattern so that a corrupted copy of it can be reconstructed, and the input and the output live in the same population. **Heteroassociation** ties together patterns from different populations. In Vector-HaSH the two sides are:

- A sensory representation, which carries the information to be remembered.
- A hippocampal representation, which corresponds to a scaffold address.

The network learns the association between them. This matters because the hippocampus no longer has to reconstruct sensory content through its own recurrent attractor dynamics. It recovers an abstract address, and that address is used to rebuild the associated content.

### 3.2 Three populations, two different jobs

The architecture now has three populations:

| Population | Symbol | Role |
|---|---|---|
| Grid cells | $$G$$ | Generate the structured scaffold states |
| Hippocampus | $$H$$ | Provide stable internal addresses |
| Sensory/non-grid cells | $$S$$ | Represent the information being stored |

The grid–hippocampal circuit is the fixed scaffold, and the hippocampal–sensory circuit is the heteroassociative component. The latter has two sets of learned connections:

1. Sensory → Hippocampus, which lets a sensory input activate its associated address.
2. Hippocampus → Sensory, which lets a recovered address reconstruct its sensory content.

Both directions are learned, but they do different jobs during retrieval and aren't interchangeable.

### 3.3 Assigning an input to an address

To store a sensory pattern, the model picks a scaffold fixed point and associates the pattern with the corresponding hippocampal state. Let the sensory pattern be a vector $$s_\mu$$ and its assigned hippocampal state $$h_\mu$$, where $$\mu$$ indexes the stored association. The stored memories are then a set of pairs:

$$
(s_1,h_1),\ (s_2,h_2),\ldots,(s_P,h_P).
$$

Here $$P$$ is the number of stored patterns. The network learns two mappings:

$$
s_\mu \longrightarrow h_\mu
$$

and

$$
h_\mu \longrightarrow s_\mu.
$$

The first takes an incoming sensory pattern to its address, and the second takes the address to the sensory content. The address comes from the scaffold, so the sensory pattern has no say in the structure of the attractor landscape. This is the separation the whole architecture is built around.

### 3.4 How are these associations actually learned?

The authors use pseudoinverse learning for the hippocampal–sensory connections. It is worth looking at in some detail, because it is more specific than "two populations connected by adjustable weights."

Collect the hippocampal states into a matrix:

$$
H=
\begin{bmatrix}
| & | & & |\\
h_1 & h_2 & \cdots & h_P\\
| & | & & |
\end{bmatrix}.
$$

and the sensory patterns into:

$$
S=
\begin{bmatrix}
| & | & & |\\
s_1 & s_2 & \cdots & s_P\\
| & | & & |
\end{bmatrix}.
$$

Each column is one stored association. $$H$$ has dimensions $$N_h\times P$$ and $$S$$ has dimensions $$N_s\times P$$. The map from sensory patterns to hippocampal states is

$$
W_{hs}=HS^+.
$$

and the reverse map is

$$
W_{sh}=SH^+.
$$

Here $$S^+$$ and $$H^+$$ are the Moore–Penrose pseudoinverses. The weight matrices have dimensions

$$
W_{hs}\in\mathbb{R}^{N_h\times N_s}
$$

and

$$
W_{sh}\in\mathbb{R}^{N_s\times N_h}.
$$

so that

$$
h=W_{hs}s
$$

and

$$
s=W_{sh}h.
$$

For the binary sensory patterns of the basic model, the final sensory reconstruction also applies a sign operation.

The reason for using a pseudoinverse is that plain Hebbian learning sums the outer products of all stored pairs into one weight matrix, so the contributions interfere as more patterns are added. The pseudoinverse takes the relationships among the whole set of stored patterns into account and builds a mapping that reproduces the desired input–output pairs as well as the available dimensions allow. This helps most when the stored patterns aren't orthogonal.

There is a biological caveat. The authors describe a Hebb-like online version of the pseudoinverse rule that can be applied incrementally, but their main numerical results use the exact pseudoinverse for computational efficiency unless stated otherwise. They also show that ordinary bidirectional Hebbian learning gives the same asymptotic capacity scaling with a smaller constant. So pseudoinverse learning is the implementation behind the main results, not a claim that the circuit literally computes a matrix pseudoinverse.

### 3.5 Retrieval: What happens when the cue is corrupted?

Suppose a sensory pattern $$s_\mu$$ has been stored, and the network later sees a corrupted version of it:

$$
\widetilde{s}_\mu=s_\mu+\epsilon.
$$

where $$\epsilon$$ is noise. Recovering the original takes four successive transformations.

**Step 1. Sensory input activates the hippocampus.** The corrupted cue is projected onto the hippocampal population:

$$
h_1=\mathrm{ReLU}(W_{hs}\widetilde{s}_\mu).
$$

The result isn't necessarily the exact stored state yet, but the sensory-to-hippocampal projection already removes part of the noise.

**Step 2. The hippocampal state drives the grid scaffold.** The hippocampal activity goes through the fixed hippocampal–grid connections:

$$
g_1=\mathrm{CAN}(W_{gh}h_1).
$$

CAN stands for the continuous-attractor-network dynamics of the grid population, which push the grid state towards the nearest valid scaffold configuration.

**Step 3. The scaffold restores the hippocampal address.** The recovered grid state projects back to the hippocampus:

$$
h_2=\mathrm{ReLU}(W_{hg}g_1-\theta).
$$

This is the key step. The address is now recovered through the attractor dynamics of the fixed scaffold, and the noisy sensory cue is no longer needed to specify it.

**Step 4. The recovered address reconstructs the sensory content.** The hippocampal state is projected back into the sensory population:

$$
\widehat{s}_\mu=W_{sh}h_2.
$$

For binary sensory representations the output is thresholded:

$$
\widehat{s}_\mu=\mathrm{sgn}(W_{sh}h_2).
$$

For continuous-valued sensory representations the model uses the linear reconstruction directly. The result is the recalled sensory pattern.

### 3.6 The asymmetry in retrieval

The retrieval path can be drawn as

$$
S\longrightarrow H\longrightarrow G
$$

$$
\hspace{30mm}\downarrow
$$

$$
S\longleftarrow H\longleftarrow G
$$

The sensory cue activates the hippocampus, the grid scaffold recovers the correct internal state, and that state returns to the hippocampus before the sensory content is reconstructed. This is not a repeated attempt to reconstruct the sensory input. Two different operations are involved:

1. **Pattern completion:** the scaffold recovers the correct hippocampal attractor.
2. **Content reconstruction:** the recovered hippocampal state is decoded into sensory activity.

The fixed attractor landscape governs the first, and the learned heteroassociative weights govern the second. This is the mechanism behind separating dynamics from content.

### 3.7 Exact address, approximate content

One consequence shows up as the number of stored patterns grows. You might expect that once the scaffold recovers the right hippocampal address, the sensory pattern comes back perfectly. It doesn't have to. The address can be recovered exactly while the sensory reconstruction is only approximate.

The reason is that the hippocampal–sensory connections are still a finite-dimensional associative mapping, and their weights pick up interference as associations accumulate. The scaffold doesn't degrade in the same way, because its attractor-generating connections are kept separate. This is the basis of the memory continuum, covered in the next unit. For now the two outcomes should be kept apart:

- The scaffold can recover the correct internal address.
- The sensory decoder may reconstruct the associated content with some loss of detail.

So the network can know which memory it is retrieving without reproducing every detail of it.

### 3.8 The architectural payoff

In a conventional Hopfield network, the same plastic weights both encode the stored patterns and generate the attractor landscape used to retrieve them. Adding patterns therefore interferes with the dynamics needed to retrieve them. Vector-HaSH splits these responsibilities:

| Operation | Mechanism | What happens as memories accumulate? |
|---|---|---|
| Address generation | Fixed grid–hippocampal scaffold | Attractor structure is preserved |
| Address recovery | Scaffold dynamics | Pattern completion remains available |
| Content storage | Plastic hippocampal–sensory associations | Interference accumulates |
| Content reconstruction | Hippocampal-to-sensory projection | Recall detail can degrade |

The point is not just that there is an extra layer. The part that has to stay stable is isolated from the part that has to keep learning. The scaffold determines where to retrieve from, and the heteroassociative connections determine what comes back. That is the core of Vector-HaSH item memory.

It also changes the question. Instead of asking how many patterns the network can store, we can ask what happens to the recalled content when the address is still correct and we keep adding memories. That is where the memory cliff gives way to the memory continuum.


## Unit 4. The memory continuum: Why memories become fuzzy instead of disappearing

### 4.1 The capacity problem has moved, not disappeared

There are now two separate mechanisms: the grid–hippocampal scaffold generates stable addresses, and the heteroassociative connections store and reconstruct sensory content. The scaffold has a finite number of fixed points, and the associative weights have finite capacity too. So what happens when more sensory patterns are stored than there are hippocampal cells?

Let:

- $$N_h$$ = number of hippocampal neurons.
- $$N_s$$ = number of sensory neurons.
- $$P$$ = number of stored sensory patterns.

Vector-HaSH recalls up to $$N_h$$ patterns perfectly. Past that point, recall precision falls off gradually, and the information recovered per pattern scales roughly inversely with the number of stored patterns:

$$
I_{\mathrm{per\ pattern}}\propto\frac{1}{P}
$$

beyond the initial perfect-recall regime. This is the **memory continuum**. The network doesn't reach a point where it suddenly stops remembering. It trades the precision of each memory against the total number of memories stored.

### 4.2 Why does the scaffold survive while sensory recall degrades?

This is the central part of the mechanism. Retrieval has two stages (Unit 3):

1. Recover the hippocampal address through the grid–hippocampal attractor dynamics.
2. Decode the sensory content with the hippocampal-to-sensory weights.

The two stages behave differently as patterns accumulate. The scaffold has its own fixed attractor structure, and adding sensory associations doesn't reshape it. The heteroassociative weights, on the other hand, have to hold an increasing number of input–output relationships in a finite number of dimensions, so interference builds up in them. As a result:

- Grid states are recovered almost perfectly.
- Hippocampal states are recovered almost perfectly.
- Sensory states become progressively approximate.

This is what Figure 3f of the paper examines. The network can recover the correct address even when it can no longer reconstruct every detail of the content attached to it.

### 4.3 The Voronoi basin: Approximate does not mean incorrect

If the network recalls only an approximate version of a sensory pattern, how do we decide whether it retrieved the right memory? The authors use Voronoi regions. Picture the stored sensory patterns as points in a high-dimensional space. Each pattern has a Voronoi cell, the region of points that are closer to it than to any other stored pattern. A reconstruction can differ from the original and still sit inside the original's cell, in which case it is approximate but still identifies the correct item. In the image case, the recalled picture may have lost detail, but it is still recognisably tied to the right memory and not to another one. This separates reconstruction precision from retrieval reliability.

### 4.4 The reconstruction is consistent

The paper also shows that approximate recall is reproducible. Take two cues: the original noiseless sensory pattern, and a heavily corrupted version of it. Both produce the same approximate reconstruction. The sensory-to-hippocampal projection partly denoises the cue, the scaffold then recovers the exact hippocampal fixed point, and the hippocampal-to-sensory projection reconstructs the content from that fixed point. The reconstruction therefore doesn't depend on how badly the cue was corrupted. Two properties are involved:

- **Precision:** how closely the reconstruction resembles the original.
- **Reliability:** whether the same memory gives the same reconstruction every time.

Precision drops as memories accumulate, while reliability can stay high. This will matter again when we get to memory palaces.

### 4.5 The clothesline analogy

The paper's analogy for the architecture is a clothesline. The fixed scaffold is the line, with regularly spaced and stable positions, and sensory patterns are the clothes hung on it. Adding another piece of clothing doesn't move the positions. In a conventional Hopfield network the attractor landscape depends on the stored patterns, so the positions, depths and widths of the energy minima vary and spurious minima can appear. In Vector-HaSH the landscape is set by the structured grid states, and sensory patterns are simply associated with states that already exist. That is why the authors stress separating attractor generation from content storage.

### 4.6 What happens after all scaffold states have been used?

The scaffold is finite. Once most or all of its states are occupied, the authors list three options:

1. Stop storing new inputs.
2. Replace existing memories, for example by sensory overlap, age or random selection.
3. Let the heteroassociative weights decay slowly, which frees older addresses for reuse.

Vector-HaSH doesn't claim unlimited memory or permanent preservation of every experience. What it offers is a different capacity regime, in which content degrades gradually and the retrieval mechanism itself isn't destroyed.

### 4.7 Familiarity and novelty detection

The architecture also lets the network tell familiar inputs from novel ones. A familiar sensory input activates a hippocampal state tied to one of the scaffold's fixed points. A novel input produces hippocampal and grid-related activity that lies well outside the usual distribution of familiar states. The authors show that deviations in hippocampal firing rates are enough to separate the two, using a decoder with just two hidden units whose parameters are fixed when the scaffold forms. It doesn't need retraining when new memories are added.

Such a recognition signal can decide whether an input should go through pattern completion or trigger the creation of a new memory. This is a separate operation from reconstructing an existing memory, since the network first has to establish whether the input is familiar at all.

### 4.8 What the capacity result actually tells us

The result isn't just that Vector-HaSH stores more patterns. It is that storage capacity and retrieval quality are related differently.

| Property | Conventional Hopfield network | Vector-HaSH |
|---|---|---|
| Attractor generation | Depends on learned content | Fixed scaffold |
| Content storage | Same weights establish attractors | Separate heteroassociative weights |
| Behaviour beyond capacity | Sharp retrieval failure | Gradual loss of detail |
| Address recovery | Can fail as attractors degrade | Scaffold states remain recoverable |
| Sensory reconstruction | Collapses beyond capacity | Precision decreases progressively |

The difference is between preserving the identity of a memory and preserving every detail of its representation, and Vector-HaSH prioritises the identity. A memory can become less precise without turning into a different memory. That is the conceptual basis of the memory continuum.

---

### 4.9 What is worth reproducing computationally?

The paper's claims can be tested directly. Three experiments look most useful.

**Experiment A: Pseudoinverse capacity.** Construct random sensory patterns and corresponding hippocampal patterns, and use

$$
W_{sh}=SH^+
$$

to reconstruct the sensory patterns from the hippocampal states. Vary $$P$$ while keeping $$N_h$$ and $$N_s$$ fixed, and measure reconstruction error as the number of stored patterns grows. The prediction is perfect reconstruction up to the available hippocampal dimensionality, then progressive degradation.

**Experiment B: Correlated patterns.** The paper uses both random uncorrelated patterns and natural images, and natural images contain substantial correlations. Compare reconstruction for random binary patterns, correlated patterns, and patterns with deliberately controlled similarity. The question is whether the degradation curve depends on the structure of the stored content.

**Experiment C: Reliability versus precision.** For every stored pattern, reconstruct from a noiseless cue, a moderately corrupted cue and a heavily corrupted cue. Measure two things separately: the reconstruction error relative to the original, and whether the reconstruction stays in the correct Voronoi cell. The prediction is that precision falls while reliability stays high. This gets at the distinction that makes the continuum interesting, which a capacity curve alone doesn't.


**Four ideas to carry forward:**

1. The scaffold keeps recovering the correct hippocampal address.
2. Interference accumulates in the sensory association weights.
3. Sensory recall becomes approximate but can stay consistent and identifiable.
4. The memory continuum is a trade-off between the number of stored items and the detail with which each can be reconstructed.
## Unit 5. From item memory to sequence memory

So far the network has stored and retrieved individual sensory patterns. Episodic memory also requires remembering the order in which events happened. Take a sequence of experiences:

$$
A \rightarrow B \rightarrow C \rightarrow D
$$

Remembering the items isn't enough, because the network also has to keep the transitions between them. The question is how a network can remember long sequences without having to reconstruct a high-dimensional activity pattern at every step. The authors answer it by extending the grid-cell scaffold from item memory to sequence memory.

### 5.1 Why conventional sequence memory fails

The standard approach uses an asymmetric Hopfield network. A symmetric Hopfield network retrieves stable patterns, whereas an asymmetric one is built so that each pattern drives the next. To store a sequence

$$
\xi^1 \rightarrow \xi^2 \rightarrow \xi^3
\rightarrow \cdots \rightarrow \xi^T
$$

the network learns connections such that the current pattern produces its successor. Conceptually:

$$
s(t+1)=F(s(t))
$$

where $$F$$ stands for the learned transition dynamics. The difficulty is that the current state has to carry enough information to reconstruct the whole next state. If each state is a high-dimensional sensory pattern, the recurrent connections must preserve a large amount of information at every transition, and errors accumulate along the sequence.

The authors find that asymmetric Hopfield networks fail within about 50 steps, even when the reconstructed states are allowed to be approximate. Adding error correction from the grid–hippocampal scaffold roughly doubles this to about 100 steps but doesn't change how capacity scales with network size. This is the sequential version of the memory cliff.

### 5.2 First attempt: Use abstract grid states instead of sensory patterns

Next they ask whether the sequence could be stored in abstract scaffold states instead of the original sensory patterns. The hippocampus-to-grid connections are trained so that the current hippocampal state produces the next grid state, rather than the next sensory pattern. Capacity stays low, and in their tested configuration recall fails after about 30 steps.

The reason is that grid states, although abstract, are still large and specific activity patterns. The previous hippocampal state has to supply enough information to reconstruct the entire next grid state, so the problem has moved from sensory representations to grid representations without going away.

### 5.3 The key insight: Reconstruct the displacement, not the destination

A grid state can be turned into another grid state by a velocity input, which shifts the grid representation. That velocity is only a two-dimensional vector. So instead of asking the previous hippocampal state to reconstruct a whole high-dimensional grid pattern, the network can be asked to reconstruct the small displacement needed to reach the next state:

$$
g(t+1)=\mathrm{Shift}(g(t),v(t))
$$

where:

- $$g(t)$$ is the current grid state.
- $$v(t)$$ is the two-dimensional velocity vector.
- $$\mathrm{Shift}$$ is the grid-state transition.

The network only has to remember $$v(t)$$, and the grid dynamics generate the next state. The recurrent network remembers how to move and not the entire destination.

### 5.4 Architecture of the sequence scaffold

There are three main components:

1. The grid-cell network.
2. The hippocampal network.
3. A small multilayer perceptron (MLP) that predicts velocity.

The previous hippocampal state is fed into the MLP, which outputs a two-dimensional velocity vector. That vector drives the grid-state transition, and the new grid state generates the next hippocampal state:

$$
h(t)\rightarrow v(t)\rightarrow g(t+1)
\rightarrow h(t+1)
$$

Here $$h(t)$$ is the hippocampal representation. The MLP never has to produce the next hippocampal activity pattern. It predicts only a low-dimensional transition, and the grid network supplies the high-dimensional state.

### 5.5 Why does dimensionality reduction increase sequence capacity?

The two architectures differ in what has to be retrieved at each transition. In conventional sequence memory the previous state must reconstruct the entire next high-dimensional pattern. In Vector-HaSH it must reconstruct only a two-dimensional velocity vector, and the grid dynamics generate the high-dimensional pattern.

The authors' hypothesis is that sequence capacity depends on how much information has to be retrieved at each transition. They test it by increasing the range of possible velocities, meaning the number of distinct step lengths, so that more information is needed to specify the successor. The fraction of correctly recalled sequence decreases systematically as the range grows, in line with the theoretically expected inverse relationship to the number of bits needed to specify the velocity. So the variable that matters is not the dimensionality of the stored state but the information needed to specify its successor.

### 5.6 What did the authors actually achieve?

For the large-capacity sequence experiment they use:

- Grid periods $$\{5,9,13\}$$.
- Grid neurons $$N_g=275$$.
- Hippocampal neurons $$N_h=500$$.
- About $$3.4\times10^5$$ possible grid states in total.

With this setup they show accurate reconstruction of a 14,000-step self-avoiding random Lévy flight sequence. Separately, their statistical capacity experiment reports about $$1.5\times10^5$$ correctly recalled state–velocity associations. These are different measurements: the 14,000-step result is an illustrated sequence, while the $$1.5\times10^5$$ figure counts correctly recalled transitions. The MLP in the illustrated architecture has a single hidden layer of 250 units. Overall, the internal scaffold sequence is reproduced with essentially perfect fidelity over very long sequences.

### 5.7 From sequence scaffolds to episodic memory

A sequence of abstract scaffold states isn't yet an episodic memory, since an episode contains actual sensory experiences. For example:

$$
\text{Person A}
\rightarrow
\text{A conversation}
\rightarrow
\text{A particular room}
\rightarrow
\text{An event}
$$

Vector-HaSH attaches sensory inputs to the sequence scaffold through the heteroassociative weights. The scaffold provides the order and the sensory associations provide the content, so the network can remember sequences of sensory experiences. The scaffold doesn't have to represent physical movement. For episodes without a clear spatial or metric variable, the scaffold trajectory can be chosen arbitrarily, which means a spatially structured representation can organise entirely non-spatial experiences.

### 5.8 Sequence memory and the memory continuum

The scaffold recovers its internal grid-state trajectory with essentially perfect fidelity over very long sequences, but the sensory content attached to those states still has finite capacity. The internal sequence therefore stays accurate while sensory reconstruction gets less detailed as the total memorised content grows. This is the sequence counterpart of the memory continuum from Unit 4. The authors examine it in Figures 5i and 5j. The information recovered per sensory input bit falls with sequence length, while the information per synapse approaches a non-zero constant. As before, the abstract structure of the memory is kept even when its detail is not.

## Unit 6. Navigation, spatial inference and sensory cues

The previous units showed how Vector-HaSH builds a large set of stable hippocampal states and attaches sensory patterns to them. So far the scaffold has been treated as an internal address space, but the grid-cell representation underneath it also has a spatial reading: its states can stand for locations in an environment. That raises the question of how the network keeps track of where it is as it moves, especially when sensory information is temporarily unavailable. Two complementary sources of information are involved:

1. **Path integration:** estimating displacement from self-motion or velocity signals.
2. **Sensory landmarks:** using familiar external cues to identify or correct the current position.

Vector-HaSH combines the two through its grid-cell, hippocampal and sensory circuitry.

### 6.1 From grid states to spatial navigation

A grid module represents position through the phase of its periodic activity pattern, and the phase changes as the animal moves. In the model, velocity inputs drive transitions between grid-cell states, so the grid representation evolves with movement:

$$
\text{current grid state}
\longrightarrow
\text{velocity input}
\longrightarrow
\text{updated grid state}.
$$

The network doesn't need to meet a new landmark at every step. It can carry its internal spatial representation forward using self-motion information, which is **path integration**. This is an accumulated estimate of displacement and not a direct observation of position. Starting from a known position and integrating the movement over time gives an estimate of the new position. The weakness is that a small error in the displacement estimate at each step can grow into a large error in the estimated position, and this is where landmarks come in.

### 6.2 Landmarks as external reference points

Consider an animal in a novel room. At a landmark or corner, the model initialises the phases of its grid modules at random, and velocity inputs then update those phases through path integration. During exploration the network learns associations between the grid-driven scaffold states and the sensory cues met at each location. These associations link two descriptions of the same environment:

- An internal one, held in grid and hippocampal states.
- An external one, held in sensory observations or landmarks.

The heteroassociative connections work in both directions. A sensory cue activates its associated hippocampal state, which is tied to a grid representation. Conversely, a grid-driven hippocampal state can activate the sensory pattern associated with that location. Schematically,

$$
\text{sensory landmark}
\longrightarrow
\text{hippocampal state}
\longrightarrow
\text{grid state}
$$

and

$$
\text{grid state}
\longrightarrow
\text{hippocampal state}
\longrightarrow
\text{sensory reconstruction}.
$$

So the network can use sensory information to infer an internal spatial state, or use an internal spatial state to predict the sensory information tied to that place. The grid representation is not just a map to be read from sensory input. It can also generate predictions about what should be encountered.

### 6.3 Correcting accumulated path-integration errors

Now consider walking through a familiar room in the dark. Velocity inputs keep updating the grid phases, so the network can maintain an internal position estimate without visual landmarks. Path integration is imperfect, though, and noise in the velocity inputs makes the estimated phases drift. When a familiar landmark reappears, its sensory cue activates the associated hippocampal state through the learned sensory-to-hippocampal connections, which gives a reference for correcting the internal estimate. The paper describes this as a reset of path-integration error at landmarks. The cycle is:

1. Velocity inputs update grid phases during movement.
2. The grid representation drives the corresponding hippocampal state.
3. Without sensory cues, the network keeps using its internal estimate.
4. At a familiar landmark, the sensory association retrieves the corresponding hippocampal state.
5. This corrects the spatial estimate and clears the accumulated error.

The hippocampal representation is therefore not just downstream of the grid representation. It also influences grid-cell activity, which is why the model is a coupled circuit and not a one-way hierarchy.

### 6.4 Spatial inference in both directions

The model supports two complementary operations.

**Position inference from sensory cues.** When the network meets a familiar landmark, the sensory pattern activates its associated hippocampal state. Through the fixed scaffold that state corresponds to a particular grid representation, so the network can infer its internal spatial state from the observation.

**Sensory prediction from an internal state.** When the network has a reliable grid representation but can't access the corresponding landmark, the grid-driven scaffold state activates its hippocampal representation, which reconstructs the sensory pattern associated with that location. Here the network predicts what it should observe at its estimated position.

The same learned associations support both operations. Spatial memory therefore isn't limited to recalling a location after seeing a landmark, because the internal representation can also be used to anticipate sensory information.

### 6.5 Learning a map from sparse exploration

The paper shows that after exploring only part of an environment, Vector-HaSH can predict what it will observe along an entirely new route. The network learns scaffold–landmark associations along an initial trajectory and is then tested on a different path through the same room. It predicts the expected sensory observations along the new path even though it never experienced that trajectory during learning. The authors call this **zero-shot spatial inference**.

It works because the grid state changes systematically with velocity input, and velocity integration is path-invariant. A new route doesn't require learning a new chain of transitions between sensory observations. Movement updates the grid state, and the resulting scaffold state reconstructs the sensory information associated with that location. This splits the problem in two:

- Learning which sensory information belongs to a location.
- Computing which location is reached after a given movement.

The structured dynamics of the grid scaffold handle the second part, so the network generalises beyond the exact paths it explored. The predictions aren't perfect, however. In the paper's example the model had already stored hundreds of other landmark associations, more than $$N_h$$, so it was operating in the memory continuum and the predicted landmarks are degraded versions of the originals.

### 6.6 Place-cell-like spatial tuning

The paper also looks at the spatial activity of the hippocampal and grid populations. The model's hippocampal cells show localised tuning, including the single-bump activity typical of place cells. A place cell is a hippocampal neuron that tends to fire when the animal is in a particular region of an environment. In Vector-HaSH, hippocampal activity is tied to the grid-driven scaffold states, so as the grid representation changes with position the hippocampal population shows spatially structured activity. This links the periodic code of grid cells to the localised responses of hippocampal cells.

The relationship is not just that grid cells supply coordinates and place cells read them out. The paper also demonstrates an influence in the reverse direction. The authors probe the interaction by inactivating parts of the circuit, with these results:

- With noisy velocity inputs, hippocampal inactivation can disrupt grid-cell spatial tuning.
- The relative phase relationships between co-modular grid cells can nevertheless be preserved.
- With sufficient sensory input, hippocampal tuning can stay stable even after the grid network is inactivated.

The circuit can therefore estimate position from velocity information, sensory cues, or both. Spatial estimation is supported by the interaction of internal dynamics and external reference cues.

### 6.7 The same scaffold is not restricted to physical space

The scaffold is built from structured internal states. These can be read spatially when they are associated with locations in an environment, but the representation doesn't inherently require physical space. The paper also uses the scaffold for episodic sequences (Unit 5), where transitions between states stand for progression through an ordered sequence and not for movement through a room. In that setting the low-dimensional scaffold acts as an internal coordinate system for the sequence.

This separates the structure of the representation from the meaning given to its states. A grid-driven state can index a physical location when it is associated with spatial sensory cues, and a scaffold state can just as well index an element of a non-spatial sequence when it is associated with episodic content. The scaffold supplies structured states and transitions, and the associations determine what they represent. This is one reason the authors argue that spatial representations may be useful even for memories that don't involve physical navigation.

### 6.8 What this establishes

The spatial results extend the scaffold's role beyond generating stable addresses. The grid system gives an internal representation that evolves with self-motion. Learned sensory associations connect it to landmarks and environmental observations. The hippocampal circuit lets the network infer position from sensory cues and reconstruct expected sensory information from an internal spatial state. Together this supports:

- Path integration between landmarks.
- Correction of accumulated spatial error when familiar cues return.
- Inference of internal spatial states from sensory observations.
- Prediction of sensory observations from internal states.
- Spatial inference along novel routes after sparse exploration.
- Localised hippocampal spatial tuning.

The architectural point is that the network doesn't have to choose between an internally generated position estimate and an externally observed one. The grid scaffold provides continuity between observations, and sensory landmarks provide reference points that constrain and correct the internal estimate. The architecture that separates stable addresses from sensory content also lets internally generated spatial states and external sensory information constrain each other.

## Unit 7. Independent mathematical and computational investigations

Units 1–6 follow the architecture, mechanisms, and claims of Chandra et al. (2025): separating a fixed grid–hippocampal scaffold from plastic sensory heteroassociation, seeing how scaffold attractors support error correction and strong generalization, and tracking how item memory, sequence memory, and spatial navigation behave in the model.

Unit 7 shifts gears. Rather than summarizing another section of the paper, this unit sets up a small set of independent mathematical and computational checks motivated by ideas adjacent to the model. To keep the work honest and grounded in the paper, every section here separates **what comes from the paper** from **what is an independent mathematical check or hypothesis**.

The planned progression is:

1. **Investigation 1: Circular shifts and the Discrete Fourier Transform** — a small DSP sanity check on periodic shifts and phase multiplication (independent mathematical exploration, not a claim that Vector-HaSH uses Fourier transforms).
2. **Investigation 2: Modular periodicity and the Chinese remainder theorem** — examining how combining periodic modules affects reachable state combinations and recurrence periods (connected conceptually to multi-module periods and $N_{\mathrm{patts}} = \prod_M \lambda_M^2$ for coprime periods in the paper's discrete model, though analyzed here in a simplified periodic setting).
3. **Investigation 3: Vector-HaSH retrieval and reproducing Figure 3e** — implementing the core scaffold and heteroassociative retrieval dynamics (Eqs. 1–11) on a small network and checking gradual degradation vs. a memory cliff.
4. **Investigation 4: One independent extension** — chosen only after the Figure 3e reproduction is working, with a quantitative prediction stated before running experiments.

In keeping with the notebook's split structure, the website holds the derivations, questions, predictions, and interpretation, while the companion Google Colab notebook holds the executable code, numerical outputs, and plots.

---

### 7.1 Investigation 1: Circular shifts and the Discrete Fourier Transform

#### 7.1.1 Motivation (Paper vs. Independent Exploration)

- **From the paper:** In Vector-HaSH's discrete model, each grid module's state is represented as a one-hot vector on a periodic lattice of period $\lambda$ (dimensionality $\lambda^2$ per module in the 2D lattice formulation), and velocity shifts update grid phases across steps.
- **Independent exploration:** Shifting a periodic discrete sequence rearranges its entries cyclically. As a quick DSP warm-up using familiar signal-processing tools, we can check how a circular shift in the index domain shows up as a phase factor in the Discrete Fourier Transform (DFT). This is strictly a mathematical check on periodic discrete signals—it does **not** reproduce a Vector-HaSH mechanism and does **not** imply that grid cells or hippocampal circuits compute DFTs.

#### 7.1.2 Discrete Fourier Transform and circular shift

Consider a discrete sequence $x[n]$ of length $N$, for $n = 0, 1, \ldots, N - 1$. Its DFT is

$$
X[k] = \sum_{n=0}^{N-1} x[n] e^{-j 2\pi k n / N}, \qquad k = 0, 1, \ldots, N - 1,
$$

with inverse DFT

$$
x[n] = \frac{1}{N} \sum_{k=0}^{N-1} X[k] e^{j 2\pi k n / N}.
$$

A circular shift to the right by an integer $m$ samples is defined as

$$
y[n] = x\big((n - m) \bmod N\big).
$$

Entries shifted past index $N - 1$ wrap around to the start of the sequence.

#### 7.1.3 Deriving the circular-shift property

Taking the DFT of the shifted sequence $y[n]$ gives

$$
Y[k] = \sum_{n=0}^{N-1} x\big((n - m) \bmod N\big) e^{-j 2\pi k n / N}.
$$

Substitute $r = (n - m) \bmod N$, so $n \equiv r + m \pmod N$. Because $e^{-j 2\pi k n / N}$ is periodic in $n$ with period $N$ for integer $k$, replacing $n$ by $r + m$ leaves each exponential unchanged while summing over $r = 0, 1, \ldots, N - 1$ covers the same set of terms:

$$
Y[k] = \sum_{r=0}^{N-1} x[r] e^{-j 2\pi k (r + m) / N} = e^{-j 2\pi k m / N} \sum_{r=0}^{N-1} x[r] e^{-j 2\pi k r / N}.
$$

Recognizing the remaining sum as $X[k]$, we obtain the circular-shift theorem:

$$
\boxed{Y[k] = X[k] e^{-j 2\pi k m / N}}.
$$

Since $\left|e^{-j 2\pi k m / N}\right| = 1$ for real $k$ and $m$, the magnitude spectrum is invariant under a circular shift:

$$
|Y[k]| = |X[k]|,
$$

whereas the phase shifts by

$$
\Delta \phi[k] = -\frac{2\pi k m}{N} \pmod{2\pi}
$$

(at frequency bins where $|X[k]|$ is non-negligible, since phase is ill-conditioned when magnitude is zero or near floating-point noise).

#### 7.1.4 Research question and prediction

**Research question:** When we circularly shift a discrete sequence in Python and compute its DFT directly, does it match $X[k] e^{-j 2\pi k m / N}$ up to floating-point precision, with unchanged magnitudes and a linear phase ramp in $k$?

**Predictions:**
1. The shifted sequence contains the same values as the original sequence, cyclically permuted.
2. $|Y[k]|$ and $|X[k]|$ match at every bin $k$.
3. The phase difference between $Y[k]$ and $X[k]$ follows $-\frac{2\pi k m}{N}$ wrapped to $[-\pi, \pi]$ at bins with non-zero magnitude.
4. The maximum absolute difference $\max_k |Y_{\mathrm{direct}}[k] - Y_{\mathrm{predicted}}[k]|$ is on the order of machine floating-point error ($\sim 10^{-15}$ for `float64` / `complex128`).

#### 7.1.5 Computational setup, observed output, and limitations

The implementation lives in the companion Google Colab notebook using `np.roll` and `np.fft.fft`. On the test sequence $x = [1, 2, 3, 4, 5, 2, 0, 1]$ ($N = 8$) shifted right by $m = 2$, the maximum absolute error between the direct DFT and the theoretical phase-multiplied DFT was $\epsilon \approx 3.20 \times 10^{-15}$, matching the precision prediction.

**Limitations:**
- This is a 1D discrete Fourier identity, not a model of Vector-HaSH's grid-cell lattice or hippocampal dynamics.
- Plotting refinements (clearly distinguishing magnitude curves, plotting wrapped phase difference rather than raw angles alone, and using a log scale for numerical error) belong to the Colab notebook verification; any final plot observations should only be recorded once rerun and checked.

  #### 7.1.6 Observed results
 
For $$x = [1, 2, 3, 4, 5, 2, 0, 1]$$ with $$N = 8$$ and shift $$m = 2$$, the largest difference between the direct and the predicted DFT, $$\max_k |Y_{\mathrm{direct}}[k] - Y_{\mathrm{predicted}}[k]|$$, is about $$3.20 \times 10^{-15}$$. This is floating-point precision, so the shift identity holds. The magnitude spectra overlap in every bin. The raw wrapped phase difference jumps at $$k = 2$$ and $$k = 6$$, but those are exactly the bins where the predicted phase factor equals $$-1$$, which puts the true difference on the $$\pm\pi$$ wrap boundary, and rounding error decides which side it lands on. The jumps come from phase wrapping and not from any failure of the shift theorem.

<img width="790" height="440" alt="image" src="https://github.com/user-attachments/assets/25590a2d-4af8-4c2f-a880-f666aa1cc6e9" />

<img width="790" height="440" alt="image" src="https://github.com/user-attachments/assets/b19dafce-1854-4063-83b4-0dc31d117778" />

<img width="790" height="440" alt="image" src="https://github.com/user-attachments/assets/ec0b069a-2476-4452-81fe-dacca165616e" />


Next, we move to **Investigation 2** to examine how combining periodic modules behaves under modular arithmetic and the Chinese remainder theorem, a step closer to why multi-module periods matter for state-space size.

### 7.2 Investigation 2: Modular periodicity and the Chinese remainder theorem

#### 7.2.1 Motivation

In the paper's discrete model, each grid module represents a periodic phase on a two-dimensional lattice of period $$\lambda_i$$, which gives $$\lambda_i^2$$ states per module. When the periods $$\lambda_1, \dots, \lambda_M$$ are coprime, the combined grid representation can encode $$N_{\mathrm{patts}} = \prod_i \lambda_i^2$$ distinct spatial locations (Methods). For periods $$\{3,4,5\}$$ this is 3,600, the value the paper uses in its simulations.

The investigation here is my own trial. Before dealing with two-dimensional hexagonal lattices, the same question can be asked in one dimension with modular arithmetic. If you step forward one unit at a time across several periodic modules, when does the joint state repeat, and do you visit every possible combination of module phases? This gives a number-theoretic picture of why coprime periods maximise the joint period and why shared factors shrink the reachable state space.

#### 7.2.2 Ambiguity in a single periodic module

Take one periodic module with period $$p$$. As an integer position $$x \in \mathbb{Z}_{\ge 0}$$ advances, the module records only the remainder

$$
r = x \bmod p.
$$

Two positions $$x_1$$ and $$x_2$$ give the same module state whenever

$$
x_1 \equiv x_2 \pmod p.
$$

The module can't tell $$x$$ from $$x + p$$, $$x + 2p$$ and so on, so it specifies position only up to multiples of its period. This resembles aliasing in sampled signals, but only as an analogy. The paper doesn't claim that grid cells sample in the signal-processing sense.

#### 7.2.3 Combining modules: coprime periods and the CRT

Now combine $$M$$ modules with periods $$p_1, p_2, \dots, p_M$$. Stepping forward from $$x = 0$$ produces the tuple of residues

$$
\big(x \bmod p_1,\; x \bmod p_2,\; \dots,\; x \bmod p_M\big).
$$

The **Chinese remainder theorem (CRT)** says that if the periods are pairwise coprime ($$\gcd(p_i, p_j) = 1$$ for all $$i \neq j$$), then for every tuple of remainders $$(a_1, \dots, a_M)$$ with $$0 \le a_i < p_i$$ there is a unique integer $$x$$ modulo

$$
P = \prod_{i=1}^{M} p_i
$$

such that $$x \equiv a_i \pmod{p_i}$$ for all $$i$$. For a trajectory stepping forward from $$x = 0$$, this means:

- The joint state first repeats after $$\operatorname{lcm}(p_1, \dots, p_M) = \prod_i p_i$$ steps.
- Each of the $$\prod_i p_i$$ possible residue combinations is visited exactly once before the repeat.

With the pairwise coprime periods $$\{3, 4, 5\}$$,

$$
\operatorname{lcm}(3, 4, 5) = 3 \times 4 \times 5 = 60.
$$

and all 60 possible triples $$(a_1, a_2, a_3)$$ are reached along a single unit-step trajectory.

This also explains the paper's count. In two dimensions each axis wraps independently with the same periods, so each axis covers $$\prod_i \lambda_i$$ positions and the full lattice covers $$(\prod_i \lambda_i)^2 = \prod_i \lambda_i^2$$ locations. For $$\{3,4,5\}$$ that is $$60^2 = 3600$$.

#### 7.2.4 What changes when periods share a factor?

If two periods $$p_1$$ and $$p_2$$ are not coprime, so that $$d = \gcd(p_1, p_2) > 1$$, the joint period drops from the product to the least common multiple:

$$
L = \operatorname{lcm}(p_1, p_2) = \frac{p_1 p_2}{\gcd(p_1, p_2)}.
$$

Moreover, not every pair $$(a_1, a_2)$$ comes from a single underlying integer $$x$$. The generalised Chinese remainder theorem says the system

$$
x \equiv a_1 \pmod{p_1}, \qquad x \equiv a_2 \pmod{p_2}
$$

has a solution if and only if

$$
a_1 \equiv a_2 \pmod{\gcd(p_1, p_2)}.
$$

When a solution exists, it is unique modulo $$\operatorname{lcm}(p_1, p_2)$$.

Take the non-coprime pair $$\{4, 6\}$$:

- Total possible residue pairs: $$4 \times 6 = 24$$.
- Greatest common divisor: $$\gcd(4, 6) = 2$$.
- Recurrence period: $$\operatorname{lcm}(4, 6) = \frac{24}{2} = 12$$.

Because $$\gcd(4, 6) = 2$$, a position $$x$$ leaves the same remainder modulo 2 whether it is reduced modulo 4 or modulo 6. So $$a_1$$ and $$a_2$$ must have the same parity. Starting from $$(0, 0)$$, the trajectory visits only the 12 even–even and odd–odd pairs, and the other 12 mixed-parity pairs are never reached.

#### 7.2.5 Research questions and predictions

Questions:

1. For a given set of periods, how many steps does it take for the joint residue tuple to return to $$(0, \dots, 0)$$?
2. How many distinct combinations does a single unit-step trajectory visit, compared with the total $$\prod_i p_i$$?
3. In the non-coprime case, do the unreachable pairs match the condition $$a_1 \not\equiv a_2 \pmod{\gcd(p_1, p_2)}$$?

Predictions:

- For $$\{3, 4, 5\}$$: recurrence period 60, with 60 of 60 combinations reached (100% coverage).
- For $$\{4, 6\}$$: recurrence period 12, with 12 of 24 combinations reached (50% coverage), and all 12 unreachable pairs having opposite parity.

#### 7.2.6 Computational plan and limitations

The companion Google Colab notebook will simulate unit-step trajectories for $$\{3, 4, 5\}$$ and $$\{4, 6\}$$, record the visited residue tuples, measure the step at which the first repeat occurs, and separate reachable from unreachable pairs for $$\{4, 6\}$$.

Limitations:

- This is a one-dimensional modular-arithmetic check. It doesn't reproduce Vector-HaSH's two-dimensional hexagonal lattice or its hippocampal–grid attractor dynamics.
- The paper uses coprime periods, which maximise the spatial extent that can be coded. The non-coprime case here is a contrast to build intuition and isn't a critique of the paper.

#### 7.2.7 Observed results
 
The simulated unit-step trajectories agree with the modular-arithmetic and generalised CRT predictions. For $$\{3, 4, 5\}$$ the state returns to $$(0, 0, 0)$$ at step 60, and all 60 of the 60 triples are visited. For $$\{4, 6\}$$ it returns to $$(0, 0)$$ at step 12 and visits only 12 of the 24 pairs. Every unreachable pair violates $$a \equiv b \pmod{\gcd(4, 6)}$$, meaning its two residues have opposite parity.

<img width="612" height="370" alt="image" src="https://github.com/user-attachments/assets/4b5de807-a6d7-42c2-95bb-5f8b22a34381" />


### 7.3 Investigation 3: Vector-HaSH retrieval and the memory continuum (Figure 3e)

#### 7.3.1 Motivation

The first two investigations checked elementary properties of periodic shifts and modular arithmetic in one dimension. This one goes to the mechanism the paper uses to avoid a sharp memory cliff: a fixed grid–hippocampal scaffold combined with plastic sensory heteroassociation, which gives a gradual trade-off between the number of stored patterns and reconstruction detail (the memory continuum).

Figure 3e compares Vector-HaSH with an end-to-end trained tail-biting autoencoder on correlated natural-image patterns (`bw-mini-imagenet`). In the paper, Vector-HaSH's mean-subtracted cosine similarity declines gradually as more patterns are stored, while the autoencoder shows a cliff. The investigation here is my own. I implement the core discrete equations on a modest network and look at how recall behaves as the number of stored patterns grows. It is an attempt to check the behaviour, not a figure-for-figure reproduction, and 7.3.4 lists what would have to be settled before calling it one.

#### 7.3.2 Core scaffold and heteroassociative equations

These are the discrete equations from the Methods. Each of the $$M$$ grid modules has period $$\lambda_m$$ and a one-hot state of dimension $$\lambda_m^2$$. The modules are concatenated into a binary vector $$g \in \{0, 1\}^{N_g}$$ with $$N_g = \sum_m \lambda_m^2$$. Within-module continuous-attractor recurrence is written as module-wise winner-take-all dynamics:

$$
g(t+1) = \mathrm{CAN}[g(t)],
$$

with equilibrium states indexed by $$\vec{x}$$ as $$g_{\vec{x}}$$, and $$N_{\mathrm{patts}} = \prod_m \lambda_m^2$$ for coprime periods.

Grid states project to the hippocampus through a fixed sparse random matrix $$W_{hg} \in \mathbb{R}^{N_h \times N_g}$$, which has Gaussian entries of which a fraction $$\gamma$$ is retained. With threshold $$\theta$$,

$$
h_{\vec{x}} = \mathrm{ReLU}[W_{hg} g_{\vec{x}} - \theta].
$$

The return weights from hippocampus to grid are set by Hebbian learning over the predetermined pairs $$(g_{\vec{x}}, h_{\vec{x}})$$:

$$
W_{gh} = \frac{1}{N_h} \sum_{\vec{x}} g_{\vec{x}} h_{\vec{x}}^T,
$$

which gives the scaffold recurrence

$$
g(t+1) = \mathrm{CAN}[W_{gh} h(t)],
$$

$$
h(t+2) = \mathrm{ReLU}[W_{hg} g(t+1) - \theta].
$$

To store $$N_{\mathrm{patts}}$$ sensory patterns, put them in the columns of $$S \in \mathbb{R}^{N_s \times N_{\mathrm{patts}}}$$ and the hippocampal states at their scaffold locations in the columns of $$H \in \mathbb{R}^{N_h \times N_{\mathrm{patts}}}$$. The pseudoinverse associations are

$$
W_{hs} = H S^+, \qquad W_{sh} = S H^+,
$$

where $$S^+$$ and $$H^+$$ are the Moore–Penrose pseudoinverses. For binary sensory cues, retrieval is

$$
h(t+1) = \mathrm{ReLU}[W_{hs} s(t)],
$$

$$
g(t+2) = \mathrm{CAN}[W_{gh} h(t+1)],
$$

$$
h(t+3) = \mathrm{ReLU}[W_{hg} g(t+2) - \theta],
$$

$$
s(t+4) = \mathrm{sgn}[W_{sh} h(t+3)].
$$

For continuous-valued sensory patterns the sign is replaced by the linear readout. One caution on indexing: the Methods give these steps as two separate pairs of equations, each with its own time index. The chain above joins them and shifts the later indices, so the time labels are mine and not the paper's.

#### 7.3.3 Pseudoinverse geometry and why degradation is gradual

The matrix

$$
P_H = H^+ H
$$

is an orthogonal projector. It is idempotent ($$P_H^2 = P_H$$), and its trace equals the rank of $$H$$. Because $$h_\mu = H e_\mu$$ for the $$\mu$$-th stored address, the linear part of the hippocampus-to-sensory map acts on a stored address as

$$
W_{sh} h_\mu = S H^+ H e_\mu = S P_H e_\mu.
$$

If the columns of $$H$$ are linearly independent, which requires at most $$N_h$$ stored patterns, then $$P_H$$ is the identity and $$W_{sh} h_\mu = s_\mu$$, so every stored pattern is reproduced exactly before the sign nonlinearity. This is the perfect-recall regime up to $$N_h$$ patterns. Beyond that, the rank of $$H$$ is at most $$N_h$$, which is less than the number of stored patterns. $$P_H$$ then projects onto a subspace of dimension at most $$N_h$$, and the reconstruction $$S P_H e_\mu$$ is only an approximation of $$s_\mu$$ that gets coarser as more patterns share those $$N_h$$ dimensions.

This fits the paper's separation of scaffold state recovery (attractor cleanup in the grid–hippocampal loop) from sensory decoding (a feedforward readout through $$W_{sh}$$). The decoder is not part of a monolithic recurrent matrix that also defines the attractors, so adding items degrades the fidelity of recalled content progressively and doesn't collapse the attractor landscape all at once.

#### 7.3.4 Research question, predictions and what still needs checking

The research question is whether, when the discrete scaffold and heteroassociative retrieval are simulated on a small network with an increasing number of stored patterns, sensory recall degrades gradually and not as a sudden drop to zero. The predictions are:

1. With noiseless cues, the scaffold and hippocampal states are recovered reliably across the loads tested. Sensory recall is exact up to $$N_h$$ stored patterns and then declines progressively.
2. The similarity or error curve declines smoothly with load, unlike a cliff where recall collapses past a single threshold.

To make a comparison with the paper meaningful, the setup for Fig. 3e should match what the Methods specify: $$\lambda=\{3,4,5\}$$, $$N_g=50$$, $$N_h=400$$, $$N_s=3{,}600$$, $$\gamma=0.6$$, $$\theta=0.5$$, curves averaged over five runs with different $$W_{hg}$$, and up to $$N_{\mathrm{patts}}=3{,}600$$ stored patterns. The images are 3,600 greyscale `bw-mini-imagenet` images, centre-cropped to the middle $$60\times60$$ region, from the first six classes. Some details are not spelled out in the main text or Methods:

- How the sparsification mask on $$W_{hg}$$ is chosen. A uniformly random mask is the natural reading but is an assumption.
- The exact definition of the mean-subtracted cosine similarity plotted in Fig. 3e.
- The training details of the autoencoder baseline, beyond "matched architecture and size".

These need to be checked against the Supplementary Information or the FieteLab code before any claim of reproducing the figure. A reasonable plan is to debug the equations first on synthetic random patterns in Colab, and only then move to the correlated images, noting explicitly whether the dataset and preprocessing match the paper.

#### 7.3.5 Observed results
 
In the prototype sweep ($$\lambda = \{3, 4, 5\}$$, $$N_g = 50$$, $$N_h = 400$$, $$N_s = 900$$, synthetic correlated patterns), the mean-subtracted cosine similarity is 1.0000 up to $$P = 200$$, dips slightly to 0.9947 at $$P = 400$$, and declines smoothly to 0.5576 at $$P = 1200$$, rather than dropping abruptly to zero. This is a prototype check and not a verified reproduction of Fig. 3e. There is no Hopfield cliff baseline, no `bw-mini-imagenet` data, and $$N_s$$ is 900 where the paper uses 3,600.

<img width="693" height="411" alt="image" src="https://github.com/user-attachments/assets/0a3b88b8-5ff1-4d72-ac6f-75633fce0ec2" />


### 7.4 Investigation 4: Does a fuzzy memory act like a low-pass filter? (2D FFT of reconstruction error)

#### 7.4.1 Motivation

The paper shows that as more items are stored, sensory recall degrades smoothly (the memory continuum) and doesn't collapse at a cliff. It evaluates the model on both random binary vectors and correlated natural images (described in the Methods).

Degraded or compressed images tend to lose fine edges and high spatial frequencies first, while blurry low-frequency shapes survive, which is what a low-pass filter does. So for a 2D pattern stored by heteroassociation, a question arises. When recall gets fuzzier at higher load, is the error concentrated at high spatial frequencies, spread evenly across frequencies, or shaped by the spectrum of the stored signals themselves? This is an independent signal-processing probe. The paper doesn't formulate Vector-HaSH in terms of 2D Fourier spectra or frequency filtering.

#### 7.4.2 2D reconstruction error and spatial frequency spectrum

Suppose a 2D pattern $s_{\mathrm{true}}(x, y)$ of size $N_x \times N_y$ is stored and retrieved as $s_{\mathrm{rec}}(x, y)$. The reconstruction error image is

$$e(x, y) = s_{\mathrm{rec}}(x, y) - s_{\mathrm{true}}(x, y).$$

Its two-dimensional Discrete Fourier Transform is

$$E(k_x, k_y) = \sum_{x=0}^{N_x-1} \sum_{y=0}^{N_y-1} e(x, y) e^{-j 2\pi (k_x x / N_x + k_y y / N_y)}.$$

The power spectrum is

$$P(k_x, k_y) = \lvert E(k_x, k_y)\rvert^2.$$

Binning the frequencies by radial spatial frequency

$$r = \sqrt{k_x^2 + k_y^2}$$

(taking signed frequency indices, so the high-index bins wrap to negative frequencies) shows how error power is distributed from coarse (low r) to fine (high r) spatial scales. The radial profile of the error can then be set against the radial profile of the true pattern's own power spectrum. For the paper's images, the sensory vector of length 3,600 reshapes to a 60 × 60 array.

#### 7.4.3 Research question and predictions

The question is whether, as more patterns are stored and sensory reconstruction becomes approximate, the 2D error spectrum behaves like high-frequency loss (low-pass filtering), follows the frequency distribution of the input signals, or depends on whether the inputs have strong spatial correlations.

The linear readout from 7.3.3 suggests what to expect. For continuous-valued patterns the reconstruction is $$S P_H e_\mu$$, so the error is a combination of the other stored patterns plus a shrinkage of the true one. It should therefore inherit the spectrum of the stored patterns and not impose a frequency cutoff of its own. This is an expectation from that derivation and has not been tested. It leads to two predictions:

1. For patterns without strong low-frequency dominance, such as unstructured or roughly flat-spectrum patterns, error energy should not wipe out the high frequencies while leaving the low ones intact. Interference should appear across spatial frequencies in line with the pseudoinverse readout.
2. For spatially correlated patterns, where energy is concentrated at low spatial frequencies, the error power and its radial profile should look noticeably different from the unstructured case. If the profile tracks the signal's own spectrum, the frequency bias comes from the statistics of the inputs and not from a built-in low-pass filter. A true low-pass effect would show up as the error growing relative to the signal at high $$r$$, so the comparison that matters is error power against signal power at each radius, not the absolute error spectrum alone.

#### 7.4.4 Computational plan and limitations

In the companion Google Colab notebook, 2D patterns (reshaped from the sensory vectors) will be stored in increasing numbers. For each load the notebook will compute $$e(x, y)$$ and its 2D FFT and radial power profile, and compare unstructured against correlated 2D inputs with the predictions above.

Limitations:

- Viewing reconstruction error through a 2D DFT is an independent analytical lens. It doesn't mean Vector-HaSH computes 2D Fourier transforms or acts as a frequency filter.
- The small synthetic grids or proxy 2D patterns used in Colab are for testing the spectral question cleanly, and shouldn't be confused with full-scale results on the paper's  dataset.

#### 7.4.5 Observed results
 
At $$P = 450 > N_h = 250$$ on $$24 \times 24$$ synthetic grids, the normalised radial power of $$e(x, y) = s_{\mathrm{rec}}(x, y) - s_{\mathrm{true}}(x, y)$$ follows the input signal's own radial spectrum, both for unstructured (flat) inputs and for inputs correlated at low spatial frequencies. The apparent low-pass look on correlated inputs therefore reflects where the signal's energy is concentrated and not an independent high-frequency filter.

<img width="1027" height="422" alt="image" src="https://github.com/user-attachments/assets/7ef999d9-5e09-4537-9cbc-4b222d5fc4a1" />

