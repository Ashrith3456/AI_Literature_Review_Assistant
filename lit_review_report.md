# Literature Review Assistant – Report

## Papers
- **Paper 1:** pdfs/paper1.pdf
- **Paper 2:** pdfs/paper2.pdf

---

## Summary – Paper 1
Given model class (1) and a parameterization of gϕ(ρ), a natural question is if the model is stable for the chosen model parameters ϕ and the relevant range of ρ.
Definition 2 Given a parameterization gϕ : P → Rna+nb with model parameters ϕ ∈ Rnϕ, the LPV-IO model (1) is said to be uniformly asymptotically stable if for any time ¯k, any scheduling signal ρ with ρk ∈ P, and any input u with uk = 0 ∀k > ¯k, the response yk of (1) satisfies limk→∞ yk = 0.
Lemma 3 Given parameters ϕ ∈ Rnϕ, the LPV-IO model (1) is stable as in Definition 2 if there exists a P ≻0 such that P −A⊤(ρ)PA(ρ) ≻ 0 ∀ρ ∈ P. (9) Proof.
In the above theorem, XM (ρ) and ZM (ρ) can be any function of ρ and the transformations (26),(27),(17),(18) guarantee that the resulting LPV-IO model in terms of K(ρ) is stable with P ≻ 0 a Lyapunov function for F − GK(ρ) as in (11).
Zooming out to model class (1) with coefficient functions ai(ρ), bi(ρ) described by gϕ as in (2), Theorem 10 states that if a quadratically stable DT-LPV-IO model is desired, it can be represented in an unconstrained way by a gϕ that consists two elements: matrix functions XM (ρ), ZM (ρ), L(ρ) that describe the coefficient functions in a transformed space dependent on one set of model parameters ϕ1, and a transfor- mation TXW that maps X(ρ), ZM (ρ) to K(ρ) dependent on a second set of model parameters ϕ2 = vec(XW ).
Model Parameterization and Identification Criterion A stable DT-LPV-IO model with na = 2, nb = 1 is chosen as a model for G, i.e., the model has the same order as G. Then any parameterization for L(ρ), XM (ρk), ZM (ρk) can be considered, and the model can be optimized us- ing prediction-error minimization based on unconstrained gradient-based optimization [6], [25].
D. Visualization of Stability Sets In this section, the evolution of the coefficient set that can be represented by the DT-LPV-IO model during the iterations of the optimization is visualized, i.e., the set KP in which ai(ρ), bi(ρ) can take values ∀ρ by construction, see Theorem 10.
Specifically, given XW during optimization, all coefficients K(ρ) = a1(ρ) a2(ρ) corresponding to this XW can be constructed using (17),(18),(26),(27), resulting in the coefficient sets KP of Fig.

**Keywords:** stable, stability, can, functions, such, coefficient, unconstrained, all, lpv-io, lpv, identification, any, control, set, parameterization

---

## Summary – Paper 2
That is, to compute the price function as the solution of a PDE.
f := ∂V ∂t + 1 2σ2S2 ∂2V ∂S2 + rS ∂V ∂S − rV = 0 (1) where V is the option price, t is time, σ is the volatility of the underlying asset, S is the spot price of the underlying asset, and r is the risk-free interest rate.
3.2.1 European Call Option As for an European call option, we use Black-Scholes for- mula that involves only the first derivative w.r.t ( with re- spect to ) time, but the first and second derivatives w.r.t the asset value S. We will need one boundary condition w.r.t time (the value at the expiry time t=T) and two boundary conditions with respect to S (based on the behavior of the option at S=0 and as S → ∞).
The benchmark used for european call is: The true solution for the European call option, as given by the Black-Scholes formula, is expressed by the equation: C(S, t) = S · N(d1) − X · e−r(T−t) · N(d2) (5) where: d1 and d2 are calculated as follows: d1 = ln(S/X) + (r + σ2/2)(T − t) σ √ T − t d2 = d1 − σ √ T − t 3.2.2 American Put Option To price an American put option, one needs to consider the optimal strategy of exercising the option before expiry, which depends on the underlying asset’s price, time, and other factors like volatility and interest rates.
∂t +1 2σ2S2 ∂2V ∂S2 +rS ∂V ∂S −rV )∗(max(K−S, 0)−V ) = 0 (8) • BVP1 for S = Smin: V = K • BVP2 for (S = Smax): V = 0 • IVP for t = T: V = max(K − S, 0) where K is the strike price,VAm is the value of the Amer- ican put option value as a function of time t and the under- lying asset price S. Sf (t) is the early exercise boundary, 3 which is a function of time that satisfies 0 <= Sf (t) <= K. The exercise boundary is the threshold at which it be- comes optimal for the holder to exercise the American op- tions.
The risk-free rate, a crucial parameter in option pricing models, is derived from the 1-year Treasury yield within the same time frame, which is also taken from Yahoo Finance 2.
Performance metrics for NDX 100 European Call and SPXC American Put Figure 11.
Physics-informed neural networks and op- tion pricing, 2021.

**Keywords:** option, price, american, pinn, neural, call, pricing, put, european, options, boundary, time, market, networks, value

---

## Comparison (token overlap heuristic)
- **Overlap (examples):** as a of and is → for time one function 0 which given an second in it with on that 1 3 by same f to − = (1) two
- **Unique to Paper 1:** ai(ρ), [25]. desired, class using nb be zooming u lemma model parameters optimization, iterations [6], mation ¯k, states maps parameterization gradient-based dependent stable l(ρ) (9) a1(ρ) ≻0 signal natural coefficient
- **Unique to Paper 2:** option, european strategy ∂t amer- taken strike k. w.r.t is, value bvp2 √ pricing, where: c(s, +1 price ivp spxc time, s=0 calculated d1 n(d2) other (based (s needs pde.

---

## Research Gaps (heuristic)
- Limited standardized benchmarks & head-to-head comparisons
- Weak generalization across datasets/projects; need cross-domain evaluation
- Sparse error analysis & failure taxonomy
- Reproducibility issues (datasets, seeds, exact configs)
- Limited reporting on computational cost / flakiness
Focus cues: option, time, can, price, stable, given
