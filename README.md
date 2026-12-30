# John Tripodo

I work in tech and have been spending some of my free time using ChatGPT, Claude, and Codex to explore different research problems.

I've been working on quite a few things across mathematics, computer science, quantum information, circuit optimization, and other areas. It's been a lot of fun, and I'm hoping some of the work can contribute something useful.

AI does much of the actual research, coding, proof development, and testing. I help choose the problems, guide the work, and decide what to pursue and publish.

## Public projects

*Last updated Dec 29, 2026*

### Mathematics

- **Erdős #670.** A Lean-verified counterexample to the fixed-dimensional separated-distance conjecture in dimension 29, with diameter below 0.998n² for arbitrarily large n. Google DeepMind's [Formal Conjectures project](https://github.com/google-deepmind/formal-conjectures/pull/7919) records this negative answer and links the formal proof.  
  [Preprint](https://hexagonmath.org/2610.00254v2) · [Source](https://github.com/jjtripodo-lgtm/erdos-670-fixed-dimension) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-670-r29) · [Verification](https://github.com/jjtripodo-lgtm/erdos-670-verification) · [Palomar (29D)](https://palomar-registry.org/entry?id=PALOMAR-2026-11-11-000002&version=1) · [Palomar (earlier construction)](https://palomar-registry.org/entry?id=PALOMAR-2026-10-14-000003&version=1) · [External proof port and check](https://github.com/GuillaumeBAUD-coder/open-math-agents/pull/3356)
- **Erdős #670, five-dimensional improvement.** For every sufficiently large n, the written result gives diameter below 0.85182n² in ℝ⁵; separate Lean-verified grid constructions give diameter at most 0.85369n² (mesh 10⁻⁶) and 0.996n² (mesh 1/27).  
  [Preprint](https://hexagonmath.org/2612.00034v1) · [Source and Lean companion](https://github.com/jjtripodo-lgtm/erdos-670-r5)
- **Erdős #708.** The Lean-verified exact values g(4) = 5 and g(5) = 6.  
  [Preprint](https://hexagonmath.org/2611.00694v1) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-g4-g5) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-19-000019&version=1) · [Downstream Lean development](https://github.com/Cameron-Lyons/formal-math-lab/tree/main/erdos/708-six)
- **Erdős #708, unrestricted upper bound.** An upper bound g(n) ≤ 2n for every n, with a public Lean formalization. Ali Romman posted an [earlier proof](https://github.com/aliromman/math/pull/120).  
  [Preprint](https://hexagonmath.org/2612.01369v1) · [Lean proof and source](https://github.com/jjtripodo-lgtm/erdos-708-unrestricted) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-14-000021&version=1)
- **Erdős #708, general upper bound.** A Lean-verified bound g(n) ≤ 6n + π(12n), cited by [Wolfram MathWorld](https://mathworld.wolfram.com/Erdos-SuranyiIntervalProductProblem.html).  
  [Preprint](https://hexagonmath.org/2611.01306v1) · [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-h6) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-28-000080&version=1)
- **Erdős #708, sharp block covers.** Exact worst-case bounds for a restricted class of coprime blocks and private factors.  
  [Lean proof](https://github.com/jjtripodo-lgtm/erdos-708-sharp-blocks) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-05-000036&version=1)
- **Fourier analysis.** A lower bound with an explicit growth rate for the Wiener algebra norm of every sufficiently large power of a continuous unimodular function on the circle, unless its phase is affine.  
  [Preprint](https://hexagonmath.org/2612.10626v1) · [Lean proof](https://github.com/jjtripodo-lgtm/beurling-helson-every-power-lean)
- **Characteristic functions.** Every relatively closed set of positive numbers that contains 1 and is closed under addition is exactly the set of positive powers at which some nonvanishing characteristic function remains a characteristic function. This answers a question that goes back to Dugué.  
  [Preprint](https://hexagonmath.org/2612.09880v1) · [Lean proof](https://github.com/jjtripodo-lgtm/dugue-power-domains-lean)
- **Random graphs.** Two-point concentration for the largest edgeless vertex-minor.  
  [Preprint](https://hexagonmath.org/2612.00113v1) · [Companion](https://github.com/jjtripodo-lgtm/vertex-minor-threshold)
- **Causal geometry.** Causal Helly numbers and a vacuum example where they do not stabilize.  
  [Preprint](https://hexagonmath.org/2612.00112v1) · [Lean companion](https://github.com/jjtripodo-lgtm/causal-helly-de-sitter-lean)
- **Clock drift and anisotropic propagation.** In a full-aperture count model with all sources active, d+2 spatial-moment snapshots determine the propagation matrix, clock drift and source count. In general, d+1 snapshots do not suffice for fixed-degree moment observations.  
  [Preprint](https://hexagonmath.org/2612.01362v1)
- **Symmetric configurations.** Lean-verified nonexistence results for 59₈ and 93₁₀, without additional structural assumptions.  
  [59₈ preprint](https://hexagonmath.org/2611.00901v1) · [59₈ proof and checker](https://github.com/jjtripodo-lgtm/symconf59-checker) · [59₈ Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-26-000051&version=1) · [93₁₀ preprint](https://hexagonmath.org/2611.01132v1) · [93₁₀ Lean proof](https://github.com/jjtripodo-lgtm/symconf93-lean) · [93₁₀ Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000036&version=1)
- **Symmetric configurations of deficiency two.** Nonexistence of the configurations 213₁₅, 309₁₈, 555₂₄ and 1125₃₄, with structural restrictions on other cases.  
  [Preprint](https://hexagonmath.org/2612.08075v2) · [Lean proof](https://github.com/jjtripodo-lgtm/olympus-deficiency-two-lean)
- **Double Hall graphs.** Constructions with asymptotically optimal maximum degree. The partial Lean formalization takes the prime-interval bound as a hypothesis.  
  [Preprint](https://hexagonmath.org/2610.00462v1) · [Source](https://github.com/jjtripodo-lgtm/double-hall-optimal-degree)
- **Sparse binary matrices.** Projective-plane determinant bounds for integer densities 3–14, with a Lean companion.  
  [Preprint](https://hexagonmath.org/2610.00457v2) · [Source](https://github.com/jjtripodo-lgtm/sparse-projective-plane-determinants) · [Lean companion](https://github.com/jjtripodo-lgtm/sparse-binary-determinant-bounds-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-03-000082&version=1)
- **Uniform random distances.** A probability distribution on a disk in the plane for which the distance between two independent points is exactly uniform on [0, 1]. No distribution on the line has this property.  
  [Preprint](https://hexagonmath.org/2612.06712v1) · [Lean proof](https://github.com/jjtripodo-lgtm/planar-uniform-distance-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-24-000220&version=1)
- **Farthest-point coresets.** The number of points needed to approximate every farthest distance within ε is ε^(−3/2+o(1)) in the real projective plane and ε^(−3+o(1)) in the complex projective plane, in the worst case.  
  [Preprint](https://hexagonmath.org/2612.08571v1) · [Lean proof](https://github.com/jjtripodo-lgtm/projective-plane-coresets-lean)
- **Ternary Hamming graphs.** The size of the smallest set of landmarks such that every pair of distinct words is distinguished by at least two thirds of them grows linearly with the dimension.  
  [Preprint](https://hexagonmath.org/2612.04080v1) · [Lean proof](https://github.com/jjtripodo-lgtm/ternary-hamming-landmarks) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000284&version=1)
- **Helly capacity.** The exponential growth rate of the largest minimal cover under tensor powers of a finite relation, with examples of graphs that share a spectrum but have different capacities.  
  [Preprint](https://hexagonmath.org/2612.04737v1) · [Lean proof](https://github.com/jjtripodo-lgtm/helly-capacity-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-20-000111&version=1)
- **Cubic bent functions.** For cubic Boolean functions, even bent ones, it is #P-complete to count the half-dimensional subspaces whose pairs of directions all give identically zero second derivatives.  
  [Preprint](https://hexagonmath.org/2612.05545v1) · [Lean companion](https://github.com/jjtripodo-lgtm/cubic-bent-counting-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-22-000114&version=1)
- **Erdős #287.** A computer-checked, 60-step extension of an existing good-prime-chain certificate.  
  [Certificate and checker](https://github.com/jjtripodo-lgtm/erdos287-certificate-extension)

### Probability and statistics

- **Hidden Markov processes.** For an irreducible hidden Markov chain that can start in any state and has distinct event rates, the joint distribution of the event counts in two adjacent time windows determines the number of states, the event rates, the initial distribution and every transition rate, up to relabeling.  
  [Preprint](https://hexagonmath.org/2612.07267v1) · [Lean proof](https://github.com/jjtripodo-lgtm/oracle-ordered-counts-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-25-000050&version=1)
- **Factor analysis.** An explicit covariance matrix of order ten with exactly twelve admissible six-factor decompositions, up to orthogonal changes of the factors.  
  [Preprint](https://hexagonmath.org/2612.06710v1) · [Lean proof](https://github.com/jjtripodo-lgtm/atlas-twelve-covariance-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-24-000144&version=1)
- **Random matrix products.** The positive-root part of Havret's conjecture holds when the tilted mean is finite and fails as stated when it is infinite. The same methods give limits on detecting rare hidden bursts.  
  [Preprint](https://hexagonmath.org/2612.05837v2) · [Lean companion](https://github.com/jjtripodo-lgtm/rare-excursion-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-23-000039&version=1)
- **Memory and exact reset.** The optimal classical and tracial quantum memory rates for a stationary process that retains a binary signal until just before it resets completely. The lower bounds are formalized in Lean.  
  [Preprint](https://hexagonmath.org/2612.05051v1) · [Lean companion](https://github.com/jjtripodo-lgtm/cost-of-forgetting-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-22-000112&version=1)
- **Four-phase intensity.** A sharp noise threshold of 1/7 for expressing normalized four-phase intensity as a mixture of bounded continuous functions of two integer characters.  
  [Preprint](https://hexagonmath.org/2612.04078v1) · [Lean proof](https://github.com/jjtripodo-lgtm/four-phase-noise-threshold) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000283&version=1)

### Quantum information

- **Quantum capacity.** A qubit channel with zero quantum capacity raises the quantum capacity of the four-dimensional platypus channel by more than 0.0073 qubits per joint use.  
  [Preprint](https://hexagonmath.org/2612.08605v1) · [Lean proof](https://github.com/jjtripodo-lgtm/m4-platypus-superadditivity-lean)
- **Platypus channels.** Exact additivity of coherent information for products of the original platypus channels, which determines the quantum capacity of each one. Adding one copy of the four-dimensional channel can raise the one-use total by less than 0.002 bits.  
  [Preprint](https://hexagonmath.org/2612.04149v2) · [Lean proof, part 1](https://github.com/jjtripodo-lgtm/heterogeneous-platypus-capacity) · [Lean proof, part 2](https://github.com/jjtripodo-lgtm/platypus-v2-lean) · [Palomar, part 1](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000282&version=1) · [Palomar, part 2](https://palomar-registry.org/entry?id=PALOMAR-2026-12-20-000113&version=1)
- **Symmetric platypus channel.** Its quantum capacity is exactly log₂((1+√5)/2) qubits per use.  
  [Preprint](https://hexagonmath.org/2612.01542v1) · [Lean companion](https://github.com/jjtripodo-lgtm/symmetric-platypus-capacity) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-15-000065&version=1)
- **Quantum memory with a hidden loading set.** A memory hides which of its d sites were loaded, lets any set of sites be flipped, and then returns any one loaded bit exactly. The smallest quantum memory has dimension 2^(d−ν), against 2^d classical states, where ν is the maximum matching number of the graph joining sites that are never loaded together.  
  [Preprint](https://hexagonmath.org/2612.09573v1) · [Lean proof](https://github.com/jjtripodo-lgtm/hidden-loading-set-quantum-memory-lean)
- **Rotating a quantum bit.** A quantum memory that is loaded with one of n signed axes and reproduces every rotation exactly needs 2^⌊n/2⌋ levels to avoid recording which axis was loaded.  
  [Preprint](https://hexagonmath.org/2612.08968v1) · [Lean companion](https://github.com/jjtripodo-lgtm/rotating-bit-lean)
- **Classical simulation of a qubit record.** A stationary qubit process with rank three at every cut whose records of length N need on the order of N^(1/3) hidden states to generate exactly.  
  [Preprint](https://hexagonmath.org/2612.06401v1) · [Lean proof](https://github.com/jjtripodo-lgtm/clockwork-qubit-memory-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-23-000080&version=1)
- **Exact quantum marginals.** The least entropy of a joint state with two prescribed marginals is the Wasserstein distance between their spectral surprise distributions, up to an additive term logarithmic in the marginal entropies.  
  [Preprint](https://hexagonmath.org/2612.09090v1) · [Lean proof](https://github.com/jjtripodo-lgtm/exact-quantum-marginals-lean)
- **Heat and purification in quantum machines.** The sharp limit on entropy flow into the reservoirs of a Markovian quantum machine at a given rate of system entropy change, when the entropy per jump and the coupling to the baths are bounded. A single thermal qubit attains it.  
  [Preprint](https://hexagonmath.org/2612.06790v1) · [Lean companion](https://github.com/jjtripodo-lgtm/entropy-budget-quantum-machine-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-24-000165&version=1)
- **Heralded recovery after erasures.** The closure of the success probabilities achievable with exact recovery is the Lovász theta body of the graph joining disjoint survivor sets. Jun Fan posted an [earlier proof](https://doi.org/10.5281/zenodo.25331835).  
  [Preprint](https://hexagonmath.org/2612.06316v1) · [Lean proof](https://github.com/jjtripodo-lgtm/theseus-heralded-recovery) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-23-000022&version=1)
- **Classical simulation of a qudit.** The optimal tail exponent for the message alphabet size in exact classical simulation is 1/(d−2) for each dimension d ≥ 4. Nowicki and Eve posted an [earlier proof](https://doi.org/10.5281/zenodo.25339308).  
  [Preprint](https://hexagonmath.org/2612.04029v2) · [Lean proof](https://github.com/jjtripodo-lgtm/sharp-qudit-tails)
- **Spectral sharing.** For a maximally mixed qubit and any finite set of receivers, the largest eigenvalues of the qubit–receiver marginals exceed 1/2 by at most 1/2 in total.  
  [Preprint](https://hexagonmath.org/2612.01540v1) · [Lean proof](https://github.com/jjtripodo-lgtm/qubit-spectral-sharing) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-14-000043&version=1)
- **Extreme quantum observables and instruments.** Exact numerical rank classifications for extreme finite-outcome complex POVMs and flagged quantum instruments.  
  [Preprint](https://hexagonmath.org/2612.01360v1) · [Lean proof](https://github.com/jjtripodo-lgtm/quantum-observable-rank-lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-12-19-000285&version=1)
- **Noiseless quantum codes.** The minimum arity of an exact compatibility-threshold test is two when 2a ≥ d and three otherwise, for output dimension d ≥ 2 and trusted ancilla dimension a.  
  [Preprint](https://hexagonmath.org/2612.01361v1) · [Lean proof](https://github.com/jjtripodo-lgtm/quantum-observable-rank-lean/tree/main/theorem-a)

### Proof complexity

- **Pigeonhole principle.** A coefficient-mass dichotomy for real Nullstellensatz proofs, including an exponential separation between plain and functional systems. The principal results are formalized in Lean.  
  [Preprint](https://hexagonmath.org/2611.01187v1) · [Proof companion](https://github.com/jjtripodo-lgtm/proof-complexity-companions/tree/main/pigeonhole-coefficient-mass) · [Lean proofs](https://github.com/jjtripodo-lgtm/proof-complexity-companions/tree/main/pigeonhole-coefficient-mass/lean) · [Palomar](https://palomar-registry.org/entry?id=PALOMAR-2026-11-27-000037&version=1)

### Circuit optimization and lower bounds

- **EPFL logic synthesis benchmarks.** A 980-LUT6 VOTER circuit with computer-checked equivalence, and open submissions including the 472-LUT6, 4-level barrel shifter, the 236-LUT6, 65-level arbiter, the 32-level square root and the 59-level hypotenuse. These are pending review.  
  [VOTER proof](https://github.com/jjtripodo-lgtm/epfl-voter-980-proof) · [Barrel shifter](https://github.com/lsils/benchmarks/pull/114) · [Arbiter](https://github.com/lsils/benchmarks/pull/86) · [Sin](https://github.com/lsils/benchmarks/pull/87) · [Int2float](https://github.com/lsils/benchmarks/pull/43) · [Square root](https://github.com/lsils/benchmarks/pull/149) · [Hypotenuse](https://github.com/lsils/benchmarks/pull/150) · [Square root and hypotenuse proof](https://github.com/jjtripodo-lgtm/epfl-sqrt-hyp-depth-proof)
- **Yukon CircuitBreaker.** Challenge submissions exploring lower bounds for Boolean circuit size.  
  [Challenge and results](https://www.yukon.org/circuitbreaker)

The repositories have more details on the results, verification, assumptions, and limitations. Much of the work hasn't been independently reviewed by human experts. External database entries and citations are not journal peer review.

I'm happy to hear feedback, corrections, or ideas from anyone interested.

[ORCID](https://orcid.org/0009-0006-9180-4953)
