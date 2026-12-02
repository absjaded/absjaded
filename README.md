### Hansel Njago

[aaether.me](https://aaether.me) · [aaether.xyz (working investigations)](https://aaether.xyz) · [X (@abs_jaded)](https://x.com/abs_jaded) · [LinkedIn](https://www.linkedin.com/in/hansel-njago/) · `jadedhansel@gmail.com`

*A transformation can make noisy physical or biological measurements easier to model while silently discarding or distorting the structure a downstream decision depends on. The work below isolates what survives, what is lost, and which test or bound makes that difference visible.*

---

#### Research

| Problem | Verified Result | Code & Methods |
|---|---|---|
| **Testing whether mismatched models preserve shared information** | Brain recordings and vision models organize the same visual world differently. Across `768` held-out images, a linear readout maps predicted cortical responses (TRIBE v2) to vision-model features (DINOv2) at **95.57% Top-1** (`16` same-origin candidates/query), separating recoverability from geometric resemblance. | [code](https://github.com/absjaded/genesis) · [methods](https://github.com/absjaded/genesis/blob/main/docs/TECHNICAL_NOTE.md#cross-representation-readout-and-geometry) · [note](https://aaether.me/notes/representation-loss) |
| **Removing spurious correlations without distorting geometry** | On small finite cohorts, sequential debiasing and whitening undo each other. An exact two-step projection and whitening procedure eliminates both errors to machine precision across `16` controlled cohorts, cutting cross-cohort variance by **37–43%** while exposing the exact drop in mean agreement. | [code](https://github.com/absjaded/genesis#controlling-finite-sample-coupling) · [methods](https://github.com/absjaded/genesis/blob/main/docs/TECHNICAL_NOTE.md#construction-choices-and-trade-offs) |
| **Certifying effective dimensionality under finite-sample noise** | After nine consecutive textbook matrix-concentration routes hit trivial `1.0` bounds, exact rational arithmetic certifies strict lower bounds on expected effective rank across a continuous parameter interval (**≥ 5.23** brain-derived, **≥ 24.1** vision-model at `n = 4,096`), alongside exact algebraic closures and `4` formally documented dead-end proof routes. | [code](https://github.com/absjaded/genesis) · [methods](https://github.com/absjaded/genesis/blob/main/docs/TECHNICAL_NOTE.md#executable-ideal-marginal-entropy-bound) · [proof ledger](https://github.com/absjaded/genesis/blob/main/docs/PC1_PROOF_LEDGER.md) · [explorer](https://aaether.me/genesis-stage1/) |
| **Separating neural signal from drift and behavioral shortcuts** | Subject-calibrated covariance toolkit with pre-registered confound controls: controlled synthetic drift test (**0.712 → 0.490 AUC** after detrending), `54`-cell synthetic anchor-identifiability grid (`38` anchor-free, `12` one-anchor, `4` two-anchor), and separate ROAMM empirical probes (eye-tracking `0.794` vs. EEG `0.518–0.552` under distinct protocols). | [code](https://github.com/absjaded/aether) · [methods](https://github.com/absjaded/aether/blob/master/METHODS.md) |
| **Testing whether continuous-to-symbolic translation preserves identity** | Separating learned field prediction from typed program execution exposes how representation parameterization shifts held-out execution from **64/136** to **136/136** on identical frozen vision features, alongside **81** exact role-pooling collisions and **324** round trips. | [code](https://github.com/absjaded/neural-edsl) · [methods](https://github.com/absjaded/neural-edsl/blob/main/METHODS.md) |
| **Enforcing hard physical invariants over untrusted learned monitors** | Supervisory decision boundary guaranteeing hard physical limits override probabilistic warnings with auditable state traces across **18,000** replayed trajectories, **93** tests, and a **16-state Lean 4** formal override proof. | [code](https://github.com/absjaded/nispv2) · [methods](https://github.com/absjaded/nispv2/blob/main/METHODS.md) |

#### Physical & Chemical Working Investigations ([aaether.xyz](https://aaether.xyz))

- [001 — Precision Neuromodulation](https://aaether.xyz/001-precision-neuromodulation) *(Working note · v0.1)*
- [Capability Accumulation: Floor-to-Ceiling Trajectories](https://aaether.xyz/capability-accumulation) *(Working framework · v0.1)*

#### Software & Prototypes

- **[Rule induction from repeated user corrections](https://github.com/absjaded/noric)** — Inductive logic programming prototype clustering manual data fixes into reusable symbolic rules *(held-out execution curve open)*.
- **[University programme shortlisting & cutoff engine](https://github.com/absjaded/sarv2)** — Deterministic eligibility filtering and export verified against a `2,122`-programme national catalogue.
- **[Fault-tolerant metered Wi-Fi billing](https://github.com/absjaded/netthru)** — Captive-portal session controller enforcing idempotent purchase-to-access state across duplicate webhooks and router failures.
