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

## Unit 6. Questions and computational explorations

The sequence scaffold raises several questions worth testing independently. The aim is not to reproduce the paper's figures but to isolate what produces the capacity advantage.

### 6.1 Reproducing the dimensionality reduction

Build two sequence models.

**Model A: Direct transition.** Train a network to predict the next high-dimensional state directly:

$$
x(t)\rightarrow x(t+1)
$$

**Model B: Low-dimensional transition.** Train a network to predict a two-dimensional displacement:

$$
x(t)\rightarrow v(t)
$$

and use it to generate the next state through a known transition rule. Compare sequence length before failure, transition prediction error, accumulated trajectory error and sensitivity to noise. The goal is to see whether the improvement comes from reducing the information needed at each transition.

### 6.2 How does transition complexity affect recall?

The paper varies the range of possible velocities (Fig. 5e). This can be pushed further. Keep the scaffold size fixed and vary the number of possible transitions from each state, for example 4, 8, 16 and 32, then measure the fraction of correctly recalled transitions. The question is at what point more possible successors cancel the advantage of low-dimensional transition coding.

### 6.3 Does trajectory geometry matter?

The paper shows a self-avoiding random Lévy flight and a hairpin sequence. To see whether trajectory structure affects recall, compare random walks, self-avoiding walks, periodic trajectories, repeated loops and trajectories with long-range jumps, and measure how much of each is reconstructed correctly. This would separate the effect of trajectory structure from the effect of transition dimensionality.

### 6.4 A possible connection to signal processing

This is an exploratory connection, not a claim made by the paper. A trajectory gives a discrete sequence of velocity vectors:

$$
v(t)=(v_x(t),v_y(t))
$$

Each component can be analysed with the discrete Fourier transform:

$$
V_x(k)=\sum_{t=0}^{T-1}
v_x(t)e^{-i2\pi kt/T}
$$

$$
V_y(k)=\sum_{t=0}^{T-1}
v_y(t)e^{-i2\pi kt/T}
$$

Questions to look at:

1. Do periodic trajectories produce identifiable spectral peaks?
2. How does random transition noise affect the velocity spectrum?
3. Can two trajectories with similar frequency content differ greatly in sequence-recall performance?
4. Does trajectory reconstruction error correlate with spectral distortion?

The last one is the most useful, because it tests whether frequency-domain similarity actually predicts successful reconstruction. That shouldn't be assumed.

### 6.5 What happens when the transition model is imperfect?

The architecture uses a learned hippocampus-to-velocity mapping. A useful test is to add controlled errors to the velocity output:

$$
\hat v(t)=v(t)+\epsilon(t)
$$

where $$\epsilon(t)$$ is a controlled perturbation. Measure how the errors accumulate over long trajectories. This separates two possible sources of failure: incorrect velocity prediction, and failure of the grid scaffold to produce the expected next state.

### 6.6 Questions to carry forward

1. Why is a two-dimensional velocity enough to specify transitions between very high-dimensional grid states?
2. How does the number of possible next states affect the information needed at each transition?
3. Is the capacity advantage due to low dimensionality, structured geometry, or both?
4. How robust is the sequence scaffold to errors in the learned velocity mapping?
5. Can the same principle be extended to trajectories on manifolds with more than two dimensions?

The fifth is a possible mathematical extension. The paper does not establish it.

## Unit 7. Takeaway

A high-dimensional sequence doesn't necessarily need high-dimensional information at every transition. If the state space has structured geometry, the next state can be generated from a much smaller description of how to move through that space. The conceptual shift is from

$$
\text{Current state}
\rightarrow
\text{Next high-dimensional state}
$$

to

$$
\text{Current state}
\rightarrow
\text{Low-dimensional transition}
\rightarrow
\text{Next state}
$$

This ties the spatial-navigation role of grid cells to the temporal organisation of episodic memory. The central idea is to learn the transition and not the entire next state.

---
