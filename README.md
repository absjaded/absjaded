### Hansel Njago

[aaether.me](https://aaether.me) · [aaether.xyz (working investigations)](https://aaether.xyz) · [X (@abs_jaded)](https://x.com/abs_jaded) · [LinkedIn](https://www.linkedin.com/in/hansel-njago/) · `jadedhansel@gmail.com`

---

#### Research

| Problem | Verified Result | Code & Artifacts |
|---|---|---|
| **Testing whether mismatched models preserve shared information** | Brain recordings and vision models organize the same visual world differently. Across `768` held-out images, a linear readout maps predicted cortical responses (TRIBE v2) to vision-model features (DINOv2) at **95.57% Top-1** (`16` same-origin candidates/query), separating recoverability from geometric resemblance. | [code](https://github.com/absjaded/genesis) · [technical note](https://aaether.me/notes/representation-loss) |
| **Removing spurious correlations without distorting geometry** | On finite datasets, debiasing breaks covariance while restoring covariance reintroduces the confound. An exact two-step projection and whitening procedure eliminates both errors to machine precision across `16` cohorts, cutting cross-cohort variance by **37–43%** while exposing the exact drop in mean agreement. | [code](https://github.com/absjaded/genesis#controlling-finite-sample-coupling) |
| **Certifying effective dimensionality under finite-sample noise** | Exact rational arithmetic certifies strict lower bounds on expected effective rank across a continuous parameter interval (**≥ 5.23** for brain-derived and **≥ 24.1** for vision-model features at `n = 4,096`), backed by exact algebraic closures and `4` formally documented dead-end proof routes. | [code](https://github.com/absjaded/genesis) · [proof ledger](https://github.com/absjaded/genesis/blob/main/docs/PC1_PROOF_LEDGER.md) · [interactive explorer](https://aaether.me/genesis-stage1/) |
| **Separating neural signal from drift and behavioral shortcuts** | Subject-calibrated covariance toolkit with pre-registered confound controls: demonstrates how temporal drift alone produces an apparent **0.712 AUC** that collapses to **0.490** after detrending, and benchmarks neural readouts (`0.518–0.552`) directly against eye-tracking baselines (`0.794`). | [code](https://github.com/absjaded/aether) |
| **Testing whether continuous-to-symbolic translation preserves identity** | Separating learned field prediction from typed program execution exposes how representation parameterization shifts held-out execution from **64/136** to **136/136** on identical frozen vision features, alongside **81** exact role-pooling collision pairs. | [code](https://github.com/absjaded/neural-edsl) |
| **Enforcing hard physical invariants over untrusted learned monitors** | Supervisory decision boundary guaranteeing hard physical limits override probabilistic warnings with auditable state traces across **18,000** replayed trajectories, **93** tests, and a **16-state Lean 4** formal override proof. | [code](https://github.com/absjaded/nispv2) |

#### Physical & Chemical Working Investigations ([aaether.xyz](https://aaether.xyz))

- [001 — Precision Neuromodulation](https://aaether.xyz/001-precision-neuromodulation) *(Working note · v0.1)*
- [Capability Accumulation: Floor-to-Ceiling Trajectories](https://aaether.xyz/capability-accumulation) *(Working framework · v0.1)*

#### Software & Prototypes

- **[Rule induction from repeated user corrections](https://github.com/absjaded/noric)** — Inductive logic programming prototype clustering manual data fixes into reusable symbolic rules *(held-out execution curve open)*.
- **[University programme shortlisting & cutoff engine](https://github.com/absjaded/sarv2)** — Deterministic eligibility filtering and export verified against a `2,122`-programme national catalogue.
- **[Fault-tolerant metered Wi-Fi billing](https://github.com/absjaded/netthru)** — Captive-portal session controller enforcing idempotent purchase-to-access state across duplicate webhooks and router failures.
