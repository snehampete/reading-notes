---
layout: page
title: "Electrodynamics: questions that bugged me, and what answered them"
permalink: /electrodynamics-course-notes/index.html
---
<script>
window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3.2.2/es5/tex-mml-chtml.js"></script>

*AI was used to tighten the math syntax and writing corrections of this website.*



## 1. Gauss's law says flux comes out of a point charge. But div = 0 everywhere except the origin. Where does the flux come from?

- field of a point charge: $$\vec E\propto\hat r/r^2$$
- spherical divergence: $$\nabla\cdot(F_r\hat r)=\frac{1}{r^2}\partial_r(r^2F_r)$$ → with $$F_r=1/r^2$$ this is $$\frac{1}{r^2}\partial_r(1)=0$$ for $$r\neq0$$
- but flux through any sphere around the origin is $$4\pi$$, whatever the radius
- so ALL the divergence sits at the single point $$r=0$$ → delta function:

  $$
  \nabla\cdot\left(\frac{\hat r}{r^2}\right)=4\pi\delta^3(\vec r)\quad\Rightarrow\quad\nabla\cdot\vec E=\frac{q}{\epsilon_0}\delta^3(\vec r)
  $$

- dead end on the way: tried the derivative of $$\hat r$$ with respect to $$r$$ → but $$\hat r$$ doesn't change as r changes, only with angles
- moral: zero almost everywhere ≠ zero integral if there is a singularity
- ? what if the electron really is a point. self-energy $$\sim q^2/r\to\infty$$. classical physics can't handle that (link to radiation reaction, §9)
- TODO: prove the delta identity with test functions, not via the divergence theorem


## 2. What actually is the D field, and why does Gauss's law change inside a material?

- free charge $$\rho_f$$ = charge we place / that can move freely. bound charge $$\rho_b$$ = charge stuck inside atoms that shifts when the material polarises. $$\vec P$$ = polarisation (dipole moment per volume)
- $$\rho_b=-\nabla\cdot\vec P$$, total $$\rho=\rho_f+\rho_b$$
- define $$\vec D=\epsilon_0\vec E+\vec P$$ → $$\nabla\cdot\vec D=\rho_f$$
- so D = E plus the material's own response. Gauss for D only sees charge we control
- bound charge doesn't disappear, it's hidden inside D
- linear material: $$\vec P=\epsilon_0\chi_e\vec E$$ → $$\vec D=\epsilon\vec E$$
- can write $$\nabla\cdot\vec E=\rho_f/\epsilon$$ ONLY if ε is constant. if $$\epsilon=\epsilon(\vec r)$$:

  $$
  \nabla\cdot\vec E=\frac{\rho_f}{\epsilon}-\frac{\nabla\epsilon\cdot\vec E}{\epsilon}
  $$

- ? is D just convenience or does it mean something physical
- ? how E and D behave across a boundary between two ε
- ? why div D only sees free charge but curl D has no simple form


## 3. Potentials can be changed and nothing in the universe notices. So what is real?

- $$\vec E$$ and $$\vec B$$ are real, measurable. $$\vec A$$ and $$V$$ have freedom (gauge):

  $$
  \vec A'=\vec A+\nabla\lambda,\qquad V'=V-\partial_t\lambda
  $$

- Coulomb gauge: $$\nabla\cdot\vec A=0$$ → $$\nabla^2V=-\rho/\epsilon_0$$, V reacts INSTANTLY to charge?! looks like faster-than-light. fine because $$\vec A$$ compensates, E and B stay causal
- Lorenz gauge: $$\nabla\cdot\vec A+\frac{1}{c^2}\partial_tV=0$$
- exercise: shift $$\vec A\to\vec A+\vec r(t)$$ (depends only on time). how must V change?
  - need $$\nabla\lambda=\vec r(t)$$. stuck on how to integrate. integrating a partial derivative leaves an arbitrary function of the OTHER variables (like a constant of integration)
  - $$\lambda=\vec x\cdot\vec r(t)+f(t)$$ with $$\vec x=(x,y,z)$$ the observer's position
  - $$\Delta V=-\vec x\cdot\dot{\vec r}(t)-\dot f(t)$$, f arbitrary → set to 0
- ? Aharonov–Bohm: quantum particles seem to feel potentials even where E = B = 0. so is A "real" after all? look up
- TODO: write the explicit λ that takes Coulomb → Lorenz and show how the instantaneous pieces cancel


## 4. Why are metals shiny, and why can't light get deep into them?

- charge inside a conductor vanishes fast: $$\nabla\cdot\vec J_f=-\partial_t\rho_f$$ + Ohm + Gauss → $$\rho_f(t)=\rho_f(0)e^{-\sigma t/\epsilon}$$. for copper $$\epsilon_0/\sigma\sim10^{-19}$$ s (rough)
- ρ_f≈0 but current flows? net charge ≈ 0 (mobile electrons cancel lattice ions) but carriers still move
- conduction vs displacement current: $$J_c/J_d=\sigma/\omega\epsilon$$. good conductor: σ ≫ ωε
- wave in a conductor: $$\tilde k^2=\mu\epsilon\omega^2+i\mu\sigma\omega$$, $$\tilde k=k+i\kappa$$
- $$e^{-\kappa z}$$ is the decaying amplitude envelope, not the instantaneous field. skin depth $$\delta=1/\kappa$$
- good conductor: $$k=\kappa=\sqrt{\omega\mu\sigma/2}$$ → B lags E by $$\tan^{-1}(\kappa/k)=45^\circ$$
- at the surface, with $$\tilde\beta\equiv\frac{\mu_1v_1}{\mu_2\omega}\tilde k_2$$:

  $$
  \tilde E_{0R}=\frac{1-\tilde\beta}{1+\tilde\beta}\tilde E_{0I},\qquad\tilde E_{0T}=\frac{2}{1+\tilde\beta}\tilde E_{0I}
  $$

- σ → ∞: β̃ → ∞, reflection = 100% with a π phase flip → shiny
- boundary condition puzzle: why doesn't surface current survive when the Amperian loop shrinks? real conductors carry VOLUME current spread over δ, so $$\vec K_f=0$$. surface current only for ideal conductors
- caveat: uses DC σ. at optical frequencies real metals need a better model (Drude/plasma). TODO
- ? what's the microscopic origin of Ohm's law. ? polarisation current vs displacement current


## 5. Why does blue light bend more than red in a prism?

- start: $$n^2=1+\frac{Nq^2}{m\epsilon_0}\sum_j\frac{f_j}{\omega_j^2-\omega^2}$$ (electrons as springs with resonances $$\omega_j$$)
- far below resonance ($$\omega\ll\omega_j$$): multiply top and bottom by $$(\omega_j^2+\omega^2)$$ → $$\frac{f_j(\omega_j^2+\omega^2)}{\omega_j^4-\omega^4}$$, drop $$\omega^4$$, square root → Cauchy: $$n\approx A+B/\lambda^2$$
- same answer as binomial $$(1-u)^{-1}\approx1+u$$ to first order
- confusion: $$\sin\theta_2=\sin\theta_1/n$$ and n falls with λ → longer λ bends more?? NO
- mixed up two angles. refraction angle $$\theta_2$$ is measured from the normal. deviation is $$\theta_1-\theta_2$$, measured from the straight path
- blue: larger n → smaller $$\theta_2$$ → larger deviation
- ? what decides the resonances and where a material goes transparent


## 6. Why can't a hollow metal pipe carry a plain "TEM" light wave, while a coax cable can?

- first attempt went in circles: assumed $$E_z=B_z=0$$ then "proved" $$\vec E=0$$. fix: zero longitudinal components ≠ zero total field
- with $$B_z=0$$: $$(\nabla\times\vec E)_z=\partial_xE_y-\partial_yE_x=0$$ (z-component of the curl, NOT the curl of $$E_z$$)
- so $$\vec E_\perp=-\nabla_\perp V$$, and $$\nabla\cdot\vec E=0$$ gives $$\nabla_\perp^2V=0$$
- single connected metal wall = one equipotential → uniqueness → V constant → $$\vec E_\perp=0$$. no TEM
- coax works: inner and outer conductors can sit at different potentials
- so which waves DO fit? derive TE/TM instead of memorising 4 formulas:
  - fields $$f(x,y)e^{i(kz-\omega t)}$$, $$\partial_z\to ik$$, $$\partial_t\to-i\omega$$
  - expand x and y parts of the curl equations, eliminate → TE: $$E_x\propto\partial_yB_z$$, $$E_y\propto-\partial_xB_z$$
  - wave equation → $$\nabla_\perp^2B_z+k_c^2B_z=0$$, $$k_c^2=\frac{\omega^2}{c^2}-k^2$$
- TM: $$E_z=0$$ on walls → sines, m,n ≥ 1, lowest TM₁₁
- TE: $$\partial B_z/\partial n=0$$ → cosines, m or n can be 0, TE₁₀ dominant for a > b
- cutoff: $$\omega_{mn}=c\pi\sqrt{m^2/a^2+n^2/b^2}$$
- ? below cutoff k is imaginary (evanescent). where does the energy go
- ? phase velocity can exceed c but energy and group velocity can't. why is that not cheating


## 7. If I look at a source, which moment of its life am I seeing?

- information travels at c → fields at the observer depend on the source at the retarded time $$t_r=t-R/c$$ (same idea as seeing old starlight)
- trap: why isn't $$\nabla\rho(\vec r',t_r)=0$$ when the source point $$\vec r'$$ is fixed? the observer position $$\vec r$$ hides inside $$t_r$$ through $$R=|\vec r-\vec r'|$$:

  $$
  \nabla\rho(\vec r',t_r)=\dot\rho\,\nabla t_r=-\frac{\dot\rho}{c}\hat R
  $$

- step back from the source → you see it at an earlier time
- B from A: $$\nabla\times\frac{\vec J}{R}=\nabla\frac1R\times\vec J+\frac1R(\nabla t_r\times\dot{\vec J})$$, with $$\nabla\frac1R=-\frac{\hat R}{R^2}$$, $$\nabla t_r=-\frac{\hat R}{c}$$. swap the cross product order to absorb both minus signs:

  $$
  \vec B=\frac{\mu_0}{4\pi}\int\left[\frac{\vec J(t_r)}{R^2}+\frac{\dot{\vec J}(t_r)}{cR}\right]\times\hat R\,d\tau'
  $$

- why steady things don't radiate: radiation needs 1/R terms in E and B so energy flux survives at infinity. static charges and steady currents only give 1/R², Poynting ∝ 1/R⁴, flux through a huge sphere → 0
- ? how a retarded Green's function picks $$t-R/c$$ and throws away the advanced solution (effect before cause)
- ? radiation reaction and energy conservation


## 8. What does a charge flying past at nearly c look like? (and how does its field "know" where it is now?)

- notation that stopped the confusion: $$\vec R=\vec r_{\rm obs}-\vec w(t_r)$$
- the field uses the retarded position, yet for uniform motion it points away from the PRESENT position. retarded position + velocity together extrapolate it
- field flattens into a pancake perpendicular to the motion at large γ
- $$\vec E=\frac{q}{4\pi\epsilon_0}\frac{R}{(\vec R\cdot\vec u)^3}(c^2-v^2)\vec u,\qquad\vec u=c\hat R-\vec v$$
- sign puzzle: ahead of a charge moving along +x̂, $$\vec E=\frac{q}{4\pi\epsilon_0R^2}\frac{c+v}{c-v}\hat x$$. behind it, where does a minus come from?
  - the R in the numerator is the scalar magnitude, not the vector
  - behind: $$\hat R=-\hat x$$ → $$\vec u=-(c+v)\hat x$$ (one minus). $$\vec R\cdot\vec u=R(c+v)$$ (two minuses cancel). one survives:

    $$
    \vec E=-\frac{q}{4\pi\epsilon_0R^2}\frac{c-v}{c+v}\hat x
    $$

  - points left, away from +q. Coulomb intuition holds
- $$\vec u$$ is a geometric vector from the retarded-time condition, not a relative speed of light
- $$\vec B=\frac1c\hat R\times\vec E$$ looks like a plane wave, but a uniformly moving charge doesn't radiate. also $$\vec B=\frac1{c^2}\vec v\times\vec E$$ → zero on the axis of motion
- potentials: signals from the back of a moving charge must leave earlier, so it looks stretched by $$(1-\hat R\cdot\vec v/c)^{-1}$$:

  $$
  V=\frac{qc}{4\pi\epsilon_0(Rc-\vec R\cdot\vec v)},\qquad\vec A=\frac{\vec v}{c^2}V
  $$


## 9. Why do accelerating charges shine, and why do circular colliders burn so much energy?

- Larmor ($$v\ll c$$): $$P=\frac{\mu_0e^2a^2}{6\pi c}$$. constant velocity → no radiation, only acceleration shines
- test case: electron braking at constant a. stopping time $$T=v_0/a$$. fraction of KE radiated:

  $$
  \frac{PT}{\tfrac12mv_0^2}=\frac{\mu_0e^2a}{3\pi mcv_0}
  $$

- electric vs magnetic dipole of similar size ($$d\sim b$$, $$m_0=\pi b^2I_0$$, $$p_0=I_0d/\omega$$):

  $$
  \frac{\langle P_{\rm mag}\rangle}{\langle P_{\rm elec}\rangle}=\frac{\pi^2b^4\omega^2}{c^2d^2}\sim\pi^2\left(\frac{\omega b}{c}\right)^2\ll1\quad(b\ll\lambda)
  $$

- magnetic dipole, all zones: B has ugly 1/r² and 1/r³ near-zone terms, yet ALL of them cancel in the time-averaged Poynting vector:

  $$
  \langle\vec S\rangle=\frac{E_0^2}{2\mu_0c}\frac{\sin^2\theta}{r^2}\hat r,\qquad\langle P\rangle=\frac{4\pi E_0^2}{3\mu_0c}
  $$

- relativistic (Liénard): $$P=\frac{\mu_0q^2\gamma^6}{6\pi c}\left(a^2-\left|\frac{\vec v\times\vec a}{c}\right|^2\right)$$
- $$\vec v\parallel\vec a$$ → ∝ γ⁶. $$\vec v\perp\vec a$$ → ∝ γ⁴ (same a)
- same FORCE instead of same a: linear $$a=F/\gamma^3m$$ → γ⁶ cancels, P constant. circular $$a=F/\gamma m$$ → $$P\propto\gamma^2$$
- this is why rings lose so much to synchrotron radiation and linacs don't


## 10. Is magnetism just electricity seen from a moving frame?

- positive charge moving parallel to a neutral current-carrying wire
  - lab frame: purely magnetic force
  - charge's own frame: no magnetic force (it's at rest). but length contraction changes the spacing of charges in the wire → wire looks charged → purely electric force
  - both frames agree on what happens. magnetism and electricity are one thing in different frames
- Galilean transform fails: $$\bar x=x-vt$$ turns light $$x=ct$$ into $$\bar c=c-v$$, wave equation not invariant
- demand $$\bar x=\gamma(x-vt)$$, $$x=\gamma(\bar x+v\bar t)$$ and the same c in both frames → $$\gamma=1/\sqrt{1-v^2/c^2}$$, $$\bar t=\gamma(t-vx/c^2)$$


## Pattern in every stuck point

almost never a forgotten formula. two things that look alike treated as one: net vs mobile charge, scalar R vs vector R, refraction vs deviation angle, zero z-component vs zero field, volume vs surface current. or losing track of what's being differentiated with respect to what.


## Next rabbit holes

- waveguide modes → what do they become once the light field is quantised (photons in a pipe; waveguide QED)
- gauge freedom → phase invariance in quantum theory, Aharonov–Bohm
- electrons as springs with resonances → quantum transitions $$\Delta E=\hbar\omega$$ and oscillator strengths
- classical point charge $$\delta^3(\vec r)$$ vs a wavefunction spread out
- radiated classical power → discrete photons in the classical limit
