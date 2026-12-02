### Hansel Njago

[aaether.me](https://aaether.me) · [aaether.xyz (working investigations)](https://aaether.xyz) · [X (@abs_jaded)](https://x.com/abs_jaded) · [LinkedIn](https://www.linkedin.com/in/hansel-njago/) · `jadedhansel@gmail.com`

---

#### Research Primitives

| Mathematical Primitive | Verified Technical Scope & Evidence | Code & Artifacts |
|---|---|---|
| **Cross-representation geometry vs. linear recoverability** | Separates pairwise-distance / neighborhood agreement (`partial RSA`, kNN overlap) from held-out linear readout across mismatched spaces (`95.57%` Top-1 over `768` queries despite geometric disagreement). | [genesis](https://github.com/absjaded/genesis) · [representation-loss note](https://aaether.me/notes/representation-loss) |
| **Simultaneous residualization & covariance restoration** | Enforces $Q^\top T=0$ and $\frac{1}{n-1}T^\top T=D$ simultaneously to machine precision ($R=S-QB,\; T=RC_R^{-1/2}D^{1/2}$) across `16` cohorts ($n=512,768$), while measuring collateral SD (`−37.4% / −42.9%`) and mean trade-offs. | [genesis](https://github.com/absjaded/genesis) |
| **Certified finite-sample spectral-entropy qualification** | Exact rational interval bounds on nonlinear effective rank $r_{\mathrm{eff}}=\exp(-\sum p_i\log p_i)$ under centering & normalization ($\mathbb{E}[r_{\mathrm{eff}}]\ge 5.23,\; \ge 24.1$ at $n=4096$), plus Bareiss determinant totality, finite topology reduction, and `4` frozen proof-route obstructions. | [genesis](https://github.com/absjaded/genesis) · [PC-1 proof ledger](https://github.com/absjaded/genesis/blob/main/docs/PC1_PROOF_LEDGER.md) · [Stage 1 explorer](https://aaether.me/genesis-stage1/) |
| **Subject-calibrated SPD covariance & confound falsification** | Tangent-space matrix-log coordinates $x_{s,t}=\mathrm{vec}_{\mathrm{sym}}[\log(R_s^{-1/2}C_{s,t}R_s^{-1/2})]$ paired with drift, null, and response-entanglement controls (`AUC 0.712 → 0.490` after detrending; eye-tracking `0.794` vs. EEG `0.518–0.552`). | [aether](https://github.com/absjaded/aether) |
| **Continuous-to-symbolic binding & translational fidelity** | Measures structural loss when learned features compile into typed executable programs (`136/136` categorical vs. `64/136` ordinal on identical frozen features; `81` exact role-pooling collisions; `324` round trips). | [neural-edsl](https://github.com/absjaded/neural-edsl) |
| **Formal supervisory decision boundaries under uncertain monitors** | Separates untrusted learned warning distributions from hard physical constraint priority with auditable `PROCEED / REPLAN / ABORT` traces (`16`-state Lean 4 override proof, `93` tests, `18,000` trajectories). | [nispv2](https://github.com/absjaded/nispv2) |

#### Physical & Chemical Working Investigations ([aaether.xyz](https://aaether.xyz))

- [001 — Precision Neuromodulation](https://aaether.xyz/001-precision-neuromodulation) *(Working note · v0.1)*
- [Capability Accumulation: Floor-to-Ceiling Trajectories](https://aaether.xyz/capability-accumulation) *(Working framework · v0.1)*

#### Other Systems & Prototypes

- **[noric](https://github.com/absjaded/noric)** — Inductive logic programming prototype clustering repeated human corrections into symbolic rules *(held-out execution curve open)*.
- **[sarv2](https://github.com/absjaded/sarv2)** — University course shortlisting, cutoff comparison, and export (`2,122`-programme catalogue replay).
- **[netthru](https://github.com/absjaded/netthru)** — Metered Wi-Fi access enforcing idempotent purchase-to-session state across duplicate webhooks and router failures.
