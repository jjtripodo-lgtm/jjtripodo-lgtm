# John Tripodo

I work in tech and have been spending some of my free time using ChatGPT, Claude, and Codex to explore different research problems.

I've been working on quite a few things across mathematics, computer science, quantum information, circuit optimization, and other areas. It's been a lot of fun, and I'm hoping some of the work can contribute something useful.

AI does much of the actual research, coding, proof development, and testing. I help choose the problems, guide the work, and decide what to pursue and publish.

## Public projects

*Last updated Dec 12, 2026*

### Mathematics

- **Erdős #670.** A Lean-verified counterexample to the fixed-dimensional separated-distance conjecture in dimension 29, with diameter below 0.998n² for arbitrarily large n. Google DeepMind's [Formal Conjectures project](https://github.com/google-deepmind/formal-conjectures/pull/7919) records this negative answer and links the formal proof.  
  [Preprint](https://hexagonmath.org/2610.00254v2) · [Source](https://github.com/jjtripodo-lgtm/erdos-670-fixed-dimension) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-670-r29) · [Verification](https://github.com/jjtripodo-lgtm/erdos-670-verification) · [Palomar (29D)](https://palomar-registry.org/entry?id=PALOMAR-2026-11-11-000002&version=1) · [Palomar (earlier construction)](https://palomar-registry.org/entry?id=PALOMAR-2026-10-14-000003&version=1) · [External proof port and check](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/3356)
- **Erdős #670, five-dimensional improvement.** For every sufficiently large n, the written result gives diameter below 0.85182n² in ℝ⁵; separate Lean-verified grid constructions give diameter at most 0.85369n² (mesh 10⁻⁶) and 0.996n² (mesh 1/27).  
  [Preprint](https://hexagonmath.org/2612.00034v1) · [Source and Lean companion](https://github.com/jjtripodo-lgtm/erdos-670-r5)
- **Erdős #708.** The Lean-verified exact values g(4) = 5 and g(5) = 6.  
  [Preprint](https://hexagonmath.org/2611.00694v1) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-g4-g5) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-19-000019&version=1) · [Downstream Lean development](https://github.com/Cameron-Lyons/formal-math-lab/tree/main/erdos-708-six)
- **Erdős #708, unrestricted upper bound.** An upper bound g(n) ≤ 2n for every n, with a public Lean formalization.  
  [Preprint](https://hexagonmath.org/2612.01369v1) · [Lean proof and source](https://github.com/jjtripodo-lgtm/erdos-708-unrestricted)
- **Erdős #708, general upper bound.** A Lean-verified bound g(n) ≤ 6n + π(12n), cited by [Wolfram MathWorld](https://mathworld.wolfram.com/Erdos-SuranyiIntervalProductProblem.html).  
  [Preprint](https://hexagonmath.org/2611.01306v1) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-h6) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-28-000080&version=1)
- **Erdős #708, sharp block covers.** Exact worst-case bounds for a restricted class of coprime blocks and private factors.  
  [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-sharp-blocks) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-05-000036&version=1)
- **Covering designs.** A classification-assisted proof that C(13,7,4) = 30.  
  [Preprint](https://hexagonmath.org/2610.00669v1) · [Companion](https://github.com/jjtripodo-lgtm/c13-covering-number)
- **Random graphs.** Two-point concentration for the largest edgeless vertex-minor.  
  [Preprint](https://hexagonmath.org/2612.00113v1) · [Companion](https://github.com/jjtripodo-lgtm/vertex-minor-threshold)
- **Causal geometry.** Causal Helly numbers and a vacuum example where they do not stabilize.  
  [Preprint](https://hexagonmath.org/2612.00112v1) · [Lean companion](https://github.com/jjtripodo-lgtm/causal-helly-de-sitter-lean)
- **Clock drift and anisotropic propagation.** In a full-aperture count model with all sources active, d+2 spatial-moment snapshots determine the propagation matrix, clock drift and source count. In general, d+1 snapshots do not suffice for fixed-degree moment observations.  
  [Preprint](https://hexagonmath.org/2612.01362v1)
- **Symmetric configurations.** Lean-verified nonexistence results for 59₈ and 93₁₀, without additional structural assumptions.  
  [59₈ preprint](https://hexagonmath.org/2611.00901v1) · [59₈ proof and checker](https://github.com/jjtripodo-lgtm/symconf59-checker) · [59₈ Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-26-000051&version=1) · [93₁₀ preprint](https://hexagonmath.org/2611.01132v1) · [93₁₀ Lean proof](https://github.com/jjtripodo-lgtm/symconf93-lean) · [93₁₀ Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000036&version=1)
- **Double Hall graphs.** Constructions with asymptotically optimal maximum degree. The partial Lean formalization takes the prime-interval bound as a hypothesis.  
  [Preprint](https://hexagonmath.org/2610.00462v1) · [Source](https://github.com/jjtripodo-lgtm/double-hall-optimal-degree)
- **Sparse binary matrices.** Projective-plane determinant bounds for integer densities 3–14, with a Lean companion.  
  [Preprint](https://hexagonmath.org/2610.00457v2) · [Source](https://github.com/jjtripodo-lgtm/sparse-projective-plane-determinants)
- **Erdős #287.** A computer-checked, 60-step extension of an existing good-prime-chain certificate.  
  [Certificate and checker](https://github.com/jjtripodo-lgtm/erdos287-certificate-extension)

### Quantum information

- **Extreme quantum observables and instruments.** Exact numerical rank classifications for extreme finite-outcome complex POVMs and flagged quantum instruments.  
  [Preprint](https://hexagonmath.org/2612.01360v1)
- **Noiseless quantum codes.** The minimum arity of an exact compatibility-threshold test is two when 2a ≥ d and three otherwise, for output dimension d ≥ 2 and trusted ancilla dimension a.  
  [Preprint](https://hexagonmath.org/2612.01361v1)

### Proof complexity

- **Pigeonhole principle.** A coefficient-mass dichotomy for real Nullstellensatz proofs, including an exponential separation between plain and functional systems. The principal results are formalized in Lean.  
  [Preprint](https://hexagonmath.org/2611.01187v1) · [Proof companion](https://github.com/jjtripodo-lgtm/proof-complexity-companions/tree/main/pigeonhole-coefficient-mass) · [Lean proofs](https://github.com/jjtripodo-lgtm/proof-complexity-companions/tree/main/pigeonhole-coefficient-mass/lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000037&version=1)

### Circuit optimization and lower bounds

- **EPFL logic synthesis benchmarks.** A 980-LUT6 VOTER circuit with computer-checked equivalence, and open submissions including the 472-LUT6, 4-level barrel shifter and the 236-LUT6, 65-level arbiter. These are pending review.  
  [VOTER proof](https://github.com/jjtripodo-lgtm/epfl-voter-980-proof) · [Barrel shifter](https://github.com/lsils/benchmarks/pull/114) · [Arbiter](https://github.com/lsils/benchmarks/pull/86) · [Sin](https://github.com/lsils/benchmarks/pull/87) · [Int2float](https://github.com/lsils/benchmarks/pull/43)
- **Yukon CircuitBreaker.** Challenge submissions exploring lower bounds for Boolean circuit size.  
  [Challenge and results](https://www.yukon.org/circuitbreaker)

The repositories have more details on the results, verification, assumptions, and limitations. Much of the work hasn't been independently reviewed by human experts. External database entries and citations are not journal peer review.

I'm happy to hear feedback, corrections, or ideas from anyone interested.

[ORCID](https://orcid.org/0009-0006-9180-4953)
