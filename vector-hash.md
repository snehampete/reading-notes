---
layout: page
title: "Vector-HaSH: a memory is an address plus a smudge"
permalink: /vector-hash/index.html
---
<script>
window.MathJax = { tex: { inlineMath: [['$', '$']], displayMath: [['$$', '$$']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>

*Undergrad reading notes on Chandra, Sharma, Chaudhuri and Fiete, "Episodic and associative memory from spatial scaffolds in the hippocampus" (Nature, 2025). [DOI: 10.1038/s41586-024-08392-y](https://doi.org/10.1038/s41586-024-08392-y)*

**Honesty line:** an AI helped me draft and tidy these notes. The caveats, the Colab runs and the judgment calls about what is and isn't a real result are mine. Anything labelled "my check" is a warm-up exercise, not a claim about the paper.

---

## 1. Memories are not files

In a Hopfield network there is no little image sitting in storage. There are weights $W_{ij}$, there is a rule

$$
s_i(t+1)=\mathrm{sgn}\Big(\sum_j W_{ij}s_j-\theta_i\Big),
$$

and a memory is just a configuration the dynamics refuse to leave. With symmetric weights and no self-connections the energy
$E(\mathbf{s})=-\tfrac12\sum_{i,j}W_{ij}s_is_j+\sum_i\theta_i s_i$
never goes up under asynchronous updates, so the network slides into a valley. Valley bottom = attractor, slope = basin.

The trouble is the Hebbian rule

$$
W_{ij}=\frac1N\sum_{\mu=1}^{P}\xi_i^\mu\xi_j^\mu .
$$

One matrix is simultaneously the **landscape** (where the valleys are) and the **content** (what is stored). Every new pattern leaks crosstalk into every old one. For random patterns this holds until roughly $P_c\approx0.138N$ and then retrieval falls off a **cliff**. The cliff is not "ran out of room" so much as "I keep rebuilding the terrain I'm trying to navigate."

## 2. Most states are not attractors, and nobody checks for errors

Two things clicked here.

**An address space can be huge and cheap.** Grid modules combine multiplicatively: $M$ modules with $K$ states each give about $K^M$ combinations. The paper's example is $M=10$, $K=10^2$, so about $10^{20}$, supported by only about $10^3$ neurons. The required hippocampal size grows linearly in $M$, not exponentially.

**Having a state is not having an attractor.** Almost every activity pattern is *not* a valid address. The scaffold (fixed random grid $\to$ hippocampus weights, Hebbian-learned hippocampus $\to$ grid weights) is built so that the valid ones are stable and everything near them flows back.

So how does it fix noise? It doesn't *detect* anything. There is no comparison against a list of valid states and no error signal. A noisy state that is still inside the right basin just rolls downhill to the right address. The error correction is a geometric fact about where you're standing.

## 3. A tiny contiguous patch generalizes to everything

One would expect that stabilizing $\sim K^M$ attractors requires visiting $\sim K^M$ states. Instead, learning a short, contiguous run of grid states, with visits scaling like $O(MK_{\max})$, stabilizes the whole exponentially larger set. It is like extrapolating a whole picture from thin clues. The part I like is that it *breaks*: swap the grid states for random patterns of matched sparsity, or visit them in shuffled order, and the generalization largely falls apart. The structure is doing the work, not the count.

## 4. WHERE versus WHAT

This is the real thesis, so here it is in every metaphor I have.

| | Fixed scaffold | Plastic heteroassociation |
|---|---|---|
| Clothesline vs clothes | the line | what hangs on it |
| Folder vs file | the folder slot | the file contents |
| Role | WHERE (address) | WHAT (sensory detail) |

Sensory patterns go into the columns of $S$, their hippocampal addresses into the columns of $H$, and

$$
W_{hs}=HS^+,\qquad W_{sh}=SH^+ .
$$

Retrieval from a corrupted cue: sensory $\to$ hippocampus, grid attractor cleanup, back to hippocampus, then decode to sensory. Cleanup happens in the fixed loop. Decoding happens in the plastic readout.

The consequence is **exact address, fuzzy detail**. Past $N_h$ stored patterns the readout is squeezed through $N_h$ dimensions and per-item detail falls off roughly like $1/P$, but the scaffold keeps landing on the right address. Memories blur instead of vanishing. That is the **memory continuum**.

"Blurry" is not "wrong" because of Voronoi: a degraded reconstruction can still sit inside the original pattern's cell. Even better, the same blurry recall comes out whether the cue was clean or badly corrupted. Precision drops while reliability stays. My reading of the memory-palace idea is that this consistent-but-blurry output is perfectly usable as a stable cue to something else.

## 5. Sequences: remember how to move, not where you land

A conventional asymmetric Hopfield sequence has to rebuild a whole high-dimensional next state at every step, and errors pile up. The paper reports failure within about 50 steps, about 100 with scaffold error correction, and about 30 for the "next grid state from hippocampus" variant.

The trick is to stop reconstructing the destination:

$$
g(t+1)=\mathrm{Shift}\big(g(t),v(t)\big),
$$

where $v(t)$ is a 2D velocity and a small MLP predicts it from the previous hippocampal state. The recurrent part remembers a low-dimensional *move*, and the grid dynamics supply the high-dimensional state. What limits capacity is the information needed to specify the successor, not the size of the state.

The spatial version of the same story: velocity inputs update grid phases (path integration), noise makes the estimate **drift in the dark**, and a familiar landmark retrieves its hippocampal state and **resets** the error. Walking a new route after sparse exploration works because velocity integration doesn't care which path you took.

---

## 6. My own checks (warm-ups, not results)

I had just finished a DSP course and wanted to poke at the model's ingredients. These are exercises. None of them is a Vector-HaSH finding, and the code lives in my Colab notebook, not here.

### I1: circular shifts and the DFT

A circular shift by $m$ multiplies the DFT by a phase: $Y[k]=X[k]e^{-j2\pi km/N}$, so magnitudes don't move. For $x=[1,2,3,4,5,2,0,1]$, $N=8$, $m=2$, the direct and predicted DFTs agree to about $3.20\times10^{-15}$. The raw phase difference jumps at $k=2$ and $k=6$, but those are exactly the bins where the factor equals $-1$, sitting on the $\pm\pi$ wrap boundary, so rounding picks the side. A wrapping artifact, not a failure. Textbook identity, nothing more.

### I2: modular periods and the CRT

Pairwise coprime periods $\{3,4,5\}$ return at step 60 and visit all 60 triples. The non-coprime pair $\{4,6\}$ returns at step 12 and visits only 12 of 24 pairs, and the unreachable ones are exactly the opposite-parity pairs, as the generalized CRT says. In 2D this is why the paper's count is $60^2=3600$. Pleasant number theory, 1D only, no hexagonal lattice and no attractor dynamics.

### I3: the memory-continuum prototype (and why it felt pointless)

I implemented the discrete equations with $\lambda=\{3,4,5\}$, $N_g=50$, $N_h=400$, $N_s=900$ and synthetic correlated patterns. Mean-subtracted cosine similarity: 1.0000 up to $P=200$, 0.9947 at $P=400$, 0.5576 at $P=1200$. Smooth decline, no cliff.

Honestly, this felt pointless, and here is why. There is no Hopfield or autoencoder baseline, so "no cliff" has nothing to be compared against. I didn't use `bw-mini-imagenet`, and $N_s=900$ is not the paper's 3,600. So this is **not** a reproduction of Fig. 3e, and a smooth curve from a model that is *designed* to give a smooth curve proves very little.

The one thing I'd keep is the projector. With $P_H=H^+H$ an orthogonal projector,

$$
W_{sh}h_\mu=SH^+He_\mu=S P_H e_\mu .
$$

If $H$ has full column rank, which needs $P\le N_h$, then $P_H=I$ and every stored pattern comes back exactly before the sign nonlinearity. Past $N_h$ the projector squeezes everything into at most $N_h$ dimensions. That is the continuum in one line.

### I4: is a fuzzy memory a low-pass filter?

At $P=450>N_h=250$ on $24\times24$ synthetic grids, I took the 2D FFT of the error $e=s_{\mathrm{rec}}-s_{\mathrm{true}}$ and compared radial power. It mostly echoed the input spectrum: flat inputs gave flat-ish error, low-frequency-heavy inputs gave low-frequency-heavy error. The "low-pass look" on correlated inputs came from where the signal's energy sits, not from a built-in filter. That is what the $SP_He_\mu$ formula already suggested, so this was a confirmation, not a discovery.

---

## 7. Investigation 5: the actual bridge to my IMSc work with Arnab Pal

I1 to I4 were me borrowing tools. This one is the question I actually care about: **drift in the dark plus landmark resets looks like diffusion with stochastic resetting.**

**Model.** Let $X(t)$ be the path-integration error (estimated minus true position) in 1D. Velocity noise makes it a Brownian walk with diffusion constant $D$, and landmark encounters reset it to zero at Poisson rate $r$. The density obeys

$$
\partial_t p(x,t)=D\,\partial_x^2 p-r\,p+r\,\delta(x).
$$

**Stationary state.** Setting $\partial_t p=0$ and matching the derivative jump at the origin gives a Laplace law,

$$
p_{\mathrm{st}}(x)=\frac{\alpha}{2}e^{-\alpha|x|},\qquad \alpha=\sqrt{r/D},
$$

with variance

$$
\langle X^2\rangle_{\mathrm{st}}=\frac{2D}{r}.
$$

So the model says that, for a given noise level, resetting buys a finite error, and doubling the landmark rate halves the variance.

**Prediction that can break.** Treat $\langle X^2\rangle_{\mathrm{st}}=2D/r$ as the baseline, then ask where Vector-HaSH should violate it:

1. **Module aliasing.** A module with period $\lambda$ cannot see an error of one full period, so once the error spread approaches the smallest period, the grid estimate wraps and the clean Laplace tails should not survive.
2. **Wrong resets.** If a fraction $q$ of landmark retrievals land on the wrong scaffold address, the reset sends the error to a nonzero jump instead of $0$. The stationary law should become heavier-tailed (or multi-peaked) with variance above $2D/r$.
3. **Non-Poisson landmarks.** Real landmarks sit at places, not at random times, so the Poisson assumption itself may fail.

If the measured variance tracks $2D/r$ when $\sqrt{2D/r}\ll\lambda_{\min}$ and departs from it as that scale approaches $\lambda_{\min}$ or as $q$ grows, the picture works. If it departs earlier, or in a different direction, then the resetting-diffusion analogy is too naive. I have **not run this yet**, so it is a prediction written down in advance.

---
**Code:** all the Colab runs behind Section 6 live in [this notebook]([https://colab.research.google.com/drive/1y0-W83M77RnPqn7j9yczSA51TGl7bmoX#scrollTo=2ZQX6FkoV5FQ]. This page holds the derivations and interpretation, and the notebook holds the code, outputs and plots.
## 8. One question

When more than $N_h$ landmarks are stored, so recall is already in the blurry-but-consistent regime, does a landmark reset ever land on the wrong scaffold address, and if it does, is the damage a small phase kick within one module or a jump to a different combination of modules?
