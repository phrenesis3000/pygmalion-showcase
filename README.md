# pygmalion — certified relativistic electronic structure, by construction

**pygmalion** is a first-principles program for excited electronic states with
spin–orbit coupling (SOC), built around one principle: *every number it reports
carries its own accuracy certificate.*

> Status: in active development. Validated end-to-end on atomic fluorine and
> the OH radical. The implementation repositories are private; access is
> available to reviewers on request (see [Access](#access)).

## The problem

The quantities that decide modern materials and quantum devices — spin–orbit
splittings, multiplet ladders, intersystem-crossing energetics — sit exactly
where the standard toolbox is weakest:

- **DFT** is single-determinant: multiplet structure (e.g. the singlet states
  of the diamond NV centre) is qualitatively wrong, and SOC splittings carry
  20–100% errors with no internal warning.
- **CASSCF/CASPT2** is accurate only inside a hand-chosen active space, and
  the space hits an exponential wall (~20 orbitals) far below real active
  sites, heavy-element emitters, or coupled open shells.
- **No production method certifies its own error.** Accuracy is judged by
  folklore and by comparison to experiment after the fact.

## The method

- **Wavefunction**: a two-spinor **neural Pfaffian** — a FermiNet-style trunk
  with a Pfaffian pairing layer — representing *diabatic* states declared by
  atomic-orbital configuration fingerprints (sign-pattern LCAO occupations +
  an exact target 1-RDM). State identity is fixed by the declaration, never
  by energy ordering, and survives geometry changes.
- **Hamiltonian**: a relativistic two-component Hamiltonian (scalar +
  spin–orbit on the same footing), evaluated pointwise — no integrals, no
  empirical parameters, no external basis sets. The F-atom network below was
  trained with ZORA (the zeroth-order regular approximation).
- **Training**: states are trained jointly by minimising the **D-LSE
  residual** — the leakage of the target subspace under the exact Hamiltonian —
  with KFAC natural gradients. The subspace is then diagonalised (generalised
  eigenproblem in the overlap metric) to give adiabatic fine-structure levels.
- **Implementation**: pure Rust (zero dependencies) with a WGSL GPU twin; the
  GPU kernels are held to a standing 53-mode equivalence gate against the f64
  CPU oracle.

## The certificate

For a target subspace with projector P, the residual ‖(1−P)H P‖ is zero if and
only if the subspace is invariant under H — i.e. if the states are exact. This
σ²-style quantity is computed for every production run, so a pygmalion number
is delivered *with* the evidence for how much it should be trusted. The
surrounding theory — Kato/Temple-type bounds, estimator contracts, and a
cost-to-accuracy model — is formalised in **Lean 4**.

## Results so far

| System | Quantity | Result |
|---|---|---|
| F atom | ²P spin–orbit splitting vs NIST 404.141 cm⁻¹ | **98.2 ± 3.0%** (production protocol, N = 76,800, registered estimator) |
| OH radical | X ²Π spin–orbit constant (target 139.15 cm⁻¹) | training reads 122 → 130 cm⁻¹; variants reach the target within uncertainty; systematic study ongoing |
| F + H₂ | entrance-channel diabatic states | specified and run end-to-end against CI reference data |

A finding from the OH campaign, recorded with its full audit trail: the
*pairing convention* of the starting wavefunction moves its SOC expectation by
5–25% — a systematic that is invisible without a certificate-driven workflow,
and that took a pre-registered measurement campaign to isolate.

## Verification culture

Development runs like an experiment, not a code sprint:

- **Pre-registered predictions**, sealed before each run and scored with
  Brier scores when the run is adjudicated (781 adjudications to date).
- **Byte-identical reruns** are required before a result is accepted.
- **Documented negatives**: approaches that fail are closed with a written
  postmortem (falsified hypotheses named, over-claims withdrawn), not quietly
  dropped.
- **Formalisation**: the code-anchored Lean corpus holds **2,750 theorems**
  (~61k lines, no `sorry`, per-stage axiom audits) covering the accuracy core,
  the SOC assembly formula, the estimator theory and the cost model. A
  companion design-level corpus formalises the method's contracts
  independently (3,081 theorems).

Development model: the programme is designed and specified by the author;
the code is written by AI coding agents (Claude and Muse) working from his
specifications under the sealed-prediction regime above, and every result is
adjudicated by him before acceptance.

## Where it wins — projected resources

Estimates anchored on measured timings (60 ms per state-sample at 9 electrons
on a 4090-class GPU, ~25 trained electrons per GPU, fragmentation by a single
global Pfaffian with frozen environment blocks, transfer across states and
geometries amortised):

| Target | pygmalion (projected) | Incumbent limit |
|---|---|---|
| CH₃I photodissociation path (parallel PES + SOC) | ~3×10² GPU-hours for the path | CASPT2+RASSI 10³–10⁴ core-hours + manual state tracking |
| Ir(ppy)₃ triplet sublevels / radiative rates | 10²–10³ GPU-hours | TDDFT errors 30–100%; CAS truncated by construction |
| NV-centre singlet ladder (¹E/¹A₁, ISC energetics) | ~10³ GPU-hours | DFT qualitatively wrong; embedding CI / GW-BSE 10⁴–10⁵ core-hours, ±0.2–0.3 eV |
| SiV-centre SOC splittings (50 / 250 GHz) | ~10³ GPU-hours | no routine ab initio route; fitted models are the standard |
| P450 Compound I spin-state energetics | ~10³ GPU-hours per state point | literature spread 5–10 kcal/mol across CAS/DMRG truncations |

## Scaling path

Fragmentation splits the *ansatz*, never the Hamiltonian (approximations that
rewrite H would hide their error from the certificate): one global Pfaffian
whose pairing function is a sum of a trained active part, a frozen environment
part, and a low-rank coupling part. Exchange and Pauli between fragments stay
exact by construction; the trained parameter count follows the active region
(~25 electrons), while the frozen environment enters pointwise with distance
cutoffs. State transfer is by configuration fingerprint; geometry transfer by
fine-tuning from neighbouring structures.

Out of scope for this form, by design: band-edge-referenced quantities
(charge-transition levels) and phonon lineshapes, which need a periodic
reference and lattice dynamics respectively.

## Author

Quantum chemist (PhD; dissertation on photodissociation of heavy-atom
molecules — parallel excited-state surfaces with strong SOC), formerly
research staff at RIKEN R-CCS in the Computational Molecular Science team
(NTChem), now a software engineer at an end-to-end testing platform.
Verification is the through-line: E2E testing by day, certified wavefunctions
by night.

## Access

The implementation repositories are private. This page is the public summary;
**full repository access is available to reviewers on request.**
