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

## 1. What does it mean for a network to remember?

A useful starting point is the Hopfield network, a classical model of associative memory.

A Hopfield network does not store a memory as an explicit object or file. Instead, information is encoded in its connection weights. These weights determine the dynamics of the network and, consequently, which activity patterns are stable.

This gives a different interpretation of memory:

**A memory is a stable configuration of a dynamical system, rather than an independently stored object.**

### 1.1 Attractors as stored memories

Consider a network of \(N\) binary neurons, with states \(s_i\in\{-1,+1\}\). Its asynchronous update rule is

$$
s_i(t+1)=
\operatorname{sgn}
\left[
\sum_j W_{ij}s_j(t)-\theta_i
\right].
$$

Here, \(W_{ij}\) denotes the connection strength between neurons, and \(\theta_i\) is the activation threshold.

For symmetric weights and zero diagonal elements, the dynamics can be described using the energy function

$$
E(\mathbf{s})=
-\frac{1}{2}
\sum_{i\neq j}W_{ij}s_is_j
+\sum_i\theta_i s_i.
$$

Under asynchronous updates, this energy does not increase.

The network therefore tends towards stable configurations corresponding to local minima of its energy landscape.

These stable configurations are called **attractors**.

A stored pattern corresponds to an attractor. If the network is presented with a sufficiently similar but corrupted version of that pattern, its dynamics can drive it back towards the stored configuration.

The familiar valley analogy is useful here: an attractor is the bottom of a valley, and the surrounding basin of attraction consists of states that eventually converge towards it.

Memory retrieval is therefore a dynamical process.

### 1.2 The memory cliff

The same connection weights that establish the attractor landscape also encode the patterns that the network must remember.

This creates a capacity problem.

As more patterns are stored, their contributions to the connection matrix interfere with one another. Eventually, the network can no longer reliably maintain and retrieve all the intended attractors.

For the standard Hopfield model with randomly distributed patterns, the critical storage capacity scales approximately as

$$
P_{\mathrm{c}}\approx 0.138N,
$$

where \(P_{\mathrm{c}}\) is the number of patterns and \(N\) is the number of neurons, under the usual large-network assumptions.

Beyond the critical loading, retrieval quality deteriorates sharply.

This is the **memory cliff**: rather than simply becoming a little less accurate with every additional memory, the network can undergo a relatively abrupt loss of reliable recall.

The underlying difficulty is that the same plastic connectivity must simultaneously:

- Construct the attractor landscape.
- Encode the stored patterns.
- Preserve the ability to retrieve them despite perturbations.

These requirements become increasingly difficult to satisfy as the number of stored patterns grows.

## 2. The architectural idea behind Vector-HaSH

Vector-HaSH approaches this problem by separating the generation of stable internal states from the storage of sensory content.

Instead of asking one set of plastic connections to perform both tasks, the architecture contains two conceptually distinct components.

### 2.1 The fixed scaffold

A structured grid-cell–hippocampal circuit generates a collection of stable internal states.

The connectivity responsible for this scaffold is fixed rather than continually modified as new sensory memories are acquired.

Its role is to provide a stable representational structure.

### 2.2 Plastic heteroassociation

A separate set of connections associates sensory representations with hippocampal states.

These connections are plastic: their strengths change through learning.

A sensory pattern can therefore be associated with a particular scaffold state and subsequently retrieved through that association.

The distinction is:

| Component | Function | Connectivity |
|---|---|---|
| Spatial scaffold | Generates stable internal states | Fixed |
| Sensory association | Stores relationships between content and scaffold states | Plastic |

This is the central architectural separation in Vector-HaSH.

The scaffold supplies the stable addresses; the plastic connections attach content to those addresses.

**An address is not the memory content itself.**

A useful analogy is a filing system. A folder provides a location at which information can be organised, but the folder and the document inside it are not the same thing.

## 3. Why this separation matters

The fixed scaffold and plastic associations have different responsibilities.

The scaffold does not need to reconstruct its attractor landscape every time another sensory pattern is learned. Conversely, the sensory association weights do not need to independently generate the error-correcting dynamics of the scaffold.

This changes where interference occurs.

In a conventional Hopfield network, accumulating memories modify the same weights that establish the attractor landscape.

In Vector-HaSH, the scaffold is maintained independently of the accumulating sensory associations.

The intended consequence is that increasing the number of stored sensory patterns need not destroy the underlying attractor structure.

This does not imply unlimited or perfect memory. The sensory associations have their own finite capacity, and retrieval quality can deteriorate as more content is stored.

The important distinction is between degradation of the stored content and degradation of the mechanism used to recover its scaffold address.

## 4. A question about error correction

There is a cool point here.

How does the scaffold know that an incoming neural activity pattern is incorrect?

There is no need to assume an explicit error detector that compares the current state against a list of valid memories.

In an attractor network, error correction can emerge from the dynamics themselves.

If a perturbed state lies within the basin of attraction of a stable configuration, the network evolves towards that configuration. States outside the basins may converge elsewhere or exhibit different dynamics.

The network does not need to recognise an error as an error. Its dynamics determine where the state goes.

This raises the next mathematical question:

**What makes a particular state an attractor, and how can a fixed scaffold generate a very large collection of stable states?**

That question leads to the grid-cell modules, their periodic structure and the construction of the hippocampal attractor landscape.



