---
layout: page
title: "Burst Recruitment in Diffusive Transport: A Microscopic Construction"
permalink: /Burst-Recruitment/index.html
---
<script>
window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>

## 1. Introduction

Diffusion equations provide a fundamental framework for describing the transport of particles in physical and biological systems. In many formulations, particle recruitment is represented phenomenologically through a localized source term. While such a description specifies the location and rate of particle injection, it does not explicitly model the microscopic stochastic mechanism responsible for recruitment.

In contrast, vesicle-mediated signaling models describe recruitment as a sequence of stochastic burst events. Individual recruitment events occur randomly in time according to a Poisson process, and each event introduces a random number of particles drawn from a prescribed burst-size distribution. Consequently, the recruitment mechanism is characterized not only by an average arrival rate but also by the complete statistics of burst sizes.

My work was to combine these two modeling frameworks. The diffusion equation supplies the transport dynamics, while the vesicle model provides the microscopic recruitment mechanism. The objective is to construct a diffusion model in which particle entry is governed by stochastic burst arrivals rather than by a phenomenological source term. For clarity, the present construction neglects particle removal and considers only the coupled effects of burst recruitment and diffusion. Since the objective of this work is to construct the microscopic recruitment mechanism, omitting mortality isolates the contribution of burst entry without altering the formulation of the transport dynamics. The inclusion of particle removal constitutes an independent extension and may be incorporated subsequently through the addition of a linear removal term.

Unlike mean-field descriptions that characterize recruitment only through an average injection rate, the construction developed here preserves the complete microscopic burst process. Starting from the elementary burst-recruitment events, we derive the corresponding burst-diffusion evolution equation without introducing any averaging or coarse-graining.


## 2. Standard Diffusion Model

As a reference transport model, we consider the diffusion equation

$$
\frac{\partial \rho(x,t)}{\partial t}=D\nabla^2\rho(x,t)-\mu\rho(x,t)+\lambda\delta(x-x_0),
\tag{1}
$$

where

- $$\rho(x,t)$$ denotes the particle density,
- $$D$$ is the diffusion coefficient,
- $$\mu$$ is the particle removal rate,
- $$\lambda$$ is the recruitment rate, and
- $$\delta(x-x_0)$$ localizes recruitment at the fixed entry position $$x_0$$.

Equation (1) consists of three independent physical mechanisms: diffusion, particle removal, and recruitment. The diffusion and removal terms govern the evolution of particles already present within the system, whereas the source term specifies the introduction of new particles.

From the perspective of the present work, the transport dynamics are regarded as fixed. Our interest lies exclusively in the recruitment mechanism represented by the source term. In the conventional formulation, recruitment is described phenomenologically through the deterministic source $$\lambda\delta(x-x_0)$$, without explicitly modeling the underlying stochastic particle-entry process.


## 3. Microscopic Burst-Entry Model

The essential ingredient adopted from the vesicle model is the microscopic description of particle recruitment. Rather than the standard case that each recruitment event introduces a single particle, recruitment is modeled as a sequence of stochastic burst events.

Recruitment events occur according to a Poisson process with constant arrival rate $$\lambda$$. Let

$$
\{T_1,T_2,\ldots\}
$$

denote the corresponding sequence of recruitment times.

Associated with every recruitment event is an independent random burst size $$M_i$$, distributed according to

$$
P(M_i=m)=q_m,\qquad m=0,1,2,\ldots,
$$

where

$$
\sum_{m=0}^{\infty}q_m=1.
$$

Each recruitment event is therefore characterized by two stochastic quantities:

1. the arrival time $$T_i$$, and
2. the burst size $$M_i$$.

In the original vesicle model, the state of the system is described by the discrete particle number $$n$$. The corresponding master equation is

$$
\frac{dp_n(t)}{dt}=-(\lambda+n)p_n+(n+1)p_{n+1}+\lambda(q*p)[n],
\tag{2}
$$

where

$$
(q*p)[n]=\sum_{m=0}^{n}q_m\,p_{n-m}.
\tag{3}
$$

The convolution term represents the gain of probability into state $$n$$ arising from all possible burst sizes. For a burst of size $$m$$, the system transitions from state $$n-m$$ to state $$n$$, and each possible transition is weighted by the corresponding burst probability $$q_m$$. The burst-size distribution enters the master equation only through the convolution operator, thereby incorporating the complete burst statistics into the evolution of the probability distribution.

The convolution operator is not itself the microscopic recruitment process. Rather, it is the mathematical representation of that process for a master equation whose state variable is the discrete particle number. The underlying microscopic ingredients are the Poisson arrival process together with the burst-size distribution, and these are precisely the ingredients that will be incorporated into the diffusion model.


## 4. Construction of the Burst-Diffusion Model

The diffusion equation and the vesicle model describe complementary aspects of the particle dynamics. The diffusion equation specifies the transport of particles after they have entered the system, whereas the vesicle model specifies the microscopic mechanism through which particles are recruited.

The objective of the present construction is therefore to combine these two descriptions while preserving their respective roles. The transport dynamics are retained from the diffusion model, whereas the phenomenological recruitment term is replaced by the microscopic burst-entry process.

To construct the resulting model, we consider the evolution of the system over an infinitesimal time interval. Between successive recruitment events, particles evolve solely through diffusion. Whenever a recruitment event occurs, a random burst of particles is introduced instantaneously at the fixed entry location $$x_0$$. The subsequent motion of these particles is then governed by the same diffusion dynamics as the particles already present in the system.

Thus, the complete dynamics may be viewed as an alternating sequence of continuous diffusion and instantaneous burst-recruitment events. The remaining task is to construct a mathematical representation of this burst-recruitment process that can be incorporated into the diffusion equation.

### 4.1 Microscopic Burst Recruitment Operator

Each recruitment event is characterized by

- an arrival time $$T_i$$,
- a burst size $$M_i$$, and
- a fixed entry location $$x_0$$.

Accordingly, the contribution of a single recruitment event occurring at time $$T_i$$ may be represented as an instantaneous localized particle injection of amplitude $$M_i$$ at the entry point $$x_0$$.

The complete recruitment process is obtained by superposing the contributions from all recruitment events. This leads naturally to the microscopic burst-recruitment operator

$$
S(x,t)=\sum_i M_i\,\delta(t-T_i)\,\delta(x-x_0),
\tag{4}
$$

where the temporal Dirac delta $$\delta(t-T_i)$$ localizes the $$i$$th recruitment event in time, while the spatial Dirac delta $$\delta(x-x_0)$$ ensures that every burst is introduced at the prescribed entry location. The random coefficient $$M_i$$ specifies the number of particles injected during the corresponding recruitment event.

**Connection with the Vesicle Master Equation:** In the vesicle model, the microscopic burst process appears through the convolution operator because the state variable is the discrete particle number. In the present construction, the state is represented through a spatial particle density, and the same microscopic burst process is therefore incorporated through the burst-recruitment operator $$S(x,t)$$. Although the mathematical representations differ, both descriptions originate from the same underlying Poisson arrival process and burst-size distribution.

Equation (4) provides a microscopic description of the recruitment process without introducing any averaging or coarse-graining. Each realization of the burst process therefore corresponds to a distinct sequence of arrival times and burst sizes generated according to the underlying Poisson arrival process and burst-size distribution.


## 5. Burst-Diffusion Evolution Equation

Having constructed the microscopic burst-recruitment operator, we now try and combine it with the diffusion dynamics.

The present model assumes that particle recruitment and particle transport constitute distinct stages of the dynamics. Burst recruitment determines the stochastic introduction of particles into the system, whereas diffusion governs the subsequent motion of all particles following recruitment. Consequently, the transport dynamics remain identical to those of the standard diffusion model, with the only modification occurring in the recruitment mechanism. (Reminder: mortality is not considered here for simplicity, it can be incorporated through the addition of a linear removal term)

So the phenomenological source term is replaced by the microscopic burst-recruitment operator introduced in Eq. (4). The resulting burst-diffusion evolution equation obtained is here

$$
\frac{\partial \rho(x,t;\omega)}{\partial t}=D\nabla^2\rho(x,t;\omega)+S(x,t;\omega),
\tag{5}
$$

where

$$
S(x,t;\omega)=\sum_i M_i(\omega)\,\delta\big(t-T_i(\omega)\big)\,\delta(x-x_0).
$$

Here, $$\omega$$ denotes a realization of the underlying stochastic recruitment process. Consequently, each realization corresponds to a distinct sequence of recruitment times and burst sizes generated from the Poisson arrival process and the burst-size distribution.

Equation (5) should therefore be interpreted pathwise: for every realization of the stochastic burst process, the density evolves deterministically between successive recruitment events, while undergoing instantaneous localized increments whenever a burst occurs.


## 6. Comparison with the Standard Diffusion Model

The construction developed above preserves the diffusion dynamics of the standard model while replacing the phenomenological recruitment mechanism by a microscopic burst process.

| Standard Diffusion Model | Burst-Diffusion Model |
|---|---|
| Single-particle recruitment | Burst recruitment |
| Deterministic source | Microscopic stochastic source |
| $$\lambda\delta(x-x_0)$$ | $$\sum_i M_i\delta(t-T_i)\delta(x-x_0)$$ |
| Average recruitment rate | Complete burst statistics retained |

The essential modification introduced in the present work therefore lies entirely in the recruitment mechanism. The transport dynamics remain unchanged, while the microscopic burst statistics are preserved explicitly through the stochastic recruitment operator.


## 7. Mean Recruitment Rate

The burst-diffusion model developed above provides a microscopic description of particle recruitment in terms of individual burst events. The conventional diffusion equation is recovered by considering the average recruitment process over many realizations.

Taking the expectation of the microscopic burst-recruitment operator in Eq. (4) yields

$$
\mathbb{E}[S(x,t)]=\lambda\langle M\rangle\,\delta(x-x_0),
\tag{6}
$$

where

$$
\langle M\rangle=\sum_{m=0}^{\infty}m\,q_m
$$

is the mean burst size.

Consequently, the averaged burst-diffusion equation becomes

$$
\frac{\partial \mathbb{E}[\rho(x,t)]}{\partial t}=D\nabla^2\,\mathbb{E}[\rho(x,t)]+\lambda\langle M\rangle\,\delta(x-x_0).
\tag{7}
$$

Equation (7) recovers the familiar deterministic diffusion equation with an effective recruitment rate proportional to the mean burst size. It is important to emphasize that Eq. (7) is obtained only after averaging over realizations of the microscopic burst process. While the mean recruitment rate depends solely on the first moment of the burst-size distribution, the microscopic formulation developed in the present work retains the complete burst statistics through the individual recruitment events. Consequently, distinct burst-size distributions having the same mean produce identical averaged source terms but correspond to different microscopic recruitment processes.


## 8. Monte Carlo Simulation

To illustrate the microscopic burst-diffusion model, a Monte Carlo simulation was performed based directly on the stochastic construction developed in the previous sections.

The simulation follows the microscopic dynamics rather than the averaged diffusion equation. Recruitment events are generated according to a Poisson process with constant arrival rate $$\lambda$$. At every recruitment event, a burst size is independently sampled from the prescribed burst-size distribution $$q_m$$, and the corresponding number of particles is introduced at the fixed entry location $$x_0$$.

Between successive recruitment events, every particle undergoes independent Brownian motion with diffusion coefficient $$D$$. No particle removal is included in the present implementation, so that the simulation isolates the effect of burst recruitment on diffusive transport.

Repeating the simulation over many realizations provides a numerical representation of the stochastic burst-diffusion process and illustrates how microscopic burst events generate spatial particle distributions over time.

<img width="560" height="538" alt="image" src="https://github.com/user-attachments/assets/17f2147e-9fe3-4118-8aab-11afd0692472" />


*Figure 1: Sample realization: particle positions at snapshot times $$t=2,5,10,20$$.*

<img width="647" height="277" alt="image" src="https://github.com/user-attachments/assets/d0aa34fd-70c5-4693-af14-02b81d7c5946" />

*Figure 2: Histogram of particle positions at the final time (single realization).*

<img width="571" height="282" alt="image" src="https://github.com/user-attachments/assets/4fad6280-1c1e-4ec3-a9ac-6326e9669565" />

*Figure 3: Particle number versus time, showing discrete bursts and plateaus between recruitment events.*

<img width="525" height="267" alt="image" src="https://github.com/user-attachments/assets/b6d1baa1-7db2-4ca4-85fa-567cca593f2e" />

*Figure 4: Average density at the final time, estimated over 500 realizations, approximating $$\mathbb{E}[\rho(x,T)]$$.*

<img width="1006" height="352" alt="image" src="https://github.com/user-attachments/assets/bafc003c-3dfd-4942-b33d-d2ab01af2609" />


*Figure 5: Comparison of two burst-size distributions with equal mean burst size: deterministic $$M=2$$ (Case A) versus random $$q=(0,0.5,0,0.5)$$ (Case B). Sample paths differ even though the mean densities are similar.*

### 8.1 Simulation Algorithm

The Monte Carlo simulation proceeds according to the following steps.

1. Initialize an empty system.
2. Generate the next recruitment time from an exponential waiting-time distribution with parameter $$\lambda$$.
3. Sample a burst size from the burst-size distribution $$q_m$$.
4. Introduce the sampled number of particles at the entry position $$x_0$$.
5. Propagate every particle by Brownian motion until the next recruitment event.
6. Repeat Steps 2–5 until the final simulation time is reached.
7. Repeat the entire simulation over many independent realizations.
