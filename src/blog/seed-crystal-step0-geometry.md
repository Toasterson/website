---
title: "Does Step-0 Geometry Matter? Depth-Matched Spectral Seeding & AdamW Rank Collapse"
type: post
date: 2026-12-16
summary: "Testing whether Step-0 initialization really washes out under AdamW: across 44 controlled Dense and Sparse MoE runs, 1/√(2L) depth scaling with flat AdamW collapses o_proj rank by −72%—and matching residual learning rates plus Haar-Stiefel frames preserves +21–22% rank at zero per-step cost."
tags:
  - ai
  - pretraining
  - research
  - openwaldo
layout: post.njk
---

# Does Step-0 Geometry Matter? Depth-Matched Spectral Seeding, AdamW Rank Collapse, and Persistent Basin Divergence in Sparse MoE Transformers

**Author:** Till Wegmüller (OpenFlowLabs) · **Companion Artifacts:** [Interactive Paper Space on Hugging Face](https://huggingface.co/spaces/OpenFlowLabs/seed-crystal-paper) · [Standalone Code & Raw JSON Receipts](https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark) · [Kvasir v3 Open Architecture RFC](https://huggingface.co/OpenFlowLabs/kvasir-v3-cognitive-core)

> *Transparency disclosure:* Experimental orchestration, statistical verification, table generation, and drafting were performed with AI research assistance (OpenMausBot / Kvasir). All hypotheses, experimental gates, architectural decisions, and final editorial sign-off are mine, and every number below is generated directly from immutable raw JSON receipts archived under Apache-2.0.

Standard LLM pretraining treats Step-0 parameter initialization as interchangeable Gaussian noise under the assumption that adaptive optimization (`AdamW`) quickly erases initial weight geometry. While building pretraining foundations for Kvasir, we decided to test that assumption directly rather than taking it on faith — comparing structured Step-0 weight geometry against both multi-seed Gaussian nulls and depth-matched Maximal Update Parameterization (μP) controls across **44 controlled Dense and Sparse MoE runs**.

The result was more concrete — and more immediately useful to open pretraining codebases — than we expected.

---

## Three Falsifiable Findings

1. **The Hidden `depth_scale × AdamW` Rank-Collapse Trap (Confirmed Across `0.60B` MoE, `75.56M` Dense & `168.51M` MoE):** Scaling residual-branch output projections (`o_proj`, `down_proj`, `experts_down`) by `1 / √(2L)` while keeping a single flat scalar `AdamW` learning rate causes a **`√(2L)` relative per-step update overshoot** (`5.657×` at `L = 16`). Across 36 public 1,000-step FineWeb-Edu / WikiText-103 runs, `gauss_depth_flat` matches the theoretical overshoot almost to the decimal (**`5.508×` Dense**, **`5.672×` MoE** vs. `0.962–0.985×` on every other arm) and collapses `o_proj` energy-entropy spectral rank by **`−71.9%` / `−71.8%`** (`0.1033 ± 0.0034` Dense, `0.1003 ± 0.0039` MoE vs. `0.3674 / 0.3554` under `gauss_mup`, and `0.283` vs. `0.563` at `0.60B` Step 500). Matching residual-output learning rates via **`η_out = η / √(2L)`** (μP) eliminates the collapse completely and reduces public validation loss by **`−0.214 nats` (`−0.0655 BPB`)** Dense and **`−0.212` to `−0.222 nats` (`−0.0648` to `−0.0679 BPB`)** MoE over flat Gaussian.
2. **Factorized Causal Disentanglement Beyond μP:** Controlling explicitly for `depth_scale + μP` shows that μP drives the primary perplexity jump over flat Gaussian *without* preserving weight spectral rank or representation isotropy. Adding **Haar-uniform Stiefel isometric frames (`stiefel_mup` and `crystal_mup`)** preserves **`+20.8%–22.0%` higher `o_proj` rank** (`0.444–0.445` vs. `0.367` Dense; `0.431–0.434` vs. `0.355` MoE) and **`+14.9%–18.8%` higher `q_proj` rank** even after 1,000 high-LR (`1e-3`) WSD AdamW steps — at **zero per-step training overhead**. At `0.60B` (Stage P0, 250 steps), `Arm5_Stiefel_MuP` strictly Pareto-dominates `Arm4_Gauss_MuP` (`neut_ce −0.0478 nats`, `code_ce −0.0568`, `SPAN AUC 0.961` vs. `0.933`, `LAST off|cos| −59.5%`, `o_proj` rank `0.874` vs. `0.585`). On public `75.56M–168.51M` 1,000-step runs, matched-μP next-token NLL overlaps within 3-seed variance (`crystal_mup` attains the lowest mean MoE BPB at `2.0429 ± 0.0100`, best seed `2.0316`).
3. **Functional vs. Geometric Basin Scope (Chance-Corrected `ARI`/`NMI` Audit):** Public 3-seed audits show that **LR regime** (flat vs. μP) strongly bifurcates functional basins beyond within-arm noise (`CKA L0 = 0.61–0.64`, `Logit JS = 0.074–0.080` vs. null `0.82–0.87 / 0.045–0.049`). **Within matched μP**, functional logits converge to the same basin (`CKA Last = 0.939–0.947`, `JS = 0.041–0.047`) while weight spectra (`+21–22%` rank), `0.60B` cross-axis probe orthogonality (`LAST off|cos| = 0.128`, `−71.6%` on `Arm2_Crystal_MuP`), and modest chance-corrected MoE routing assignments (`ARI = +0.098–0.127` vs. null `+0.159–0.197`) remain separated.

---

## Why `1/√(2L)` Depth Scaling Breaks Under Flat `AdamW`

GPT-2-style initialization scales residual-branch output projections `R = {o_proj, out_proj, down_proj, experts_down}` by `1 / √(2L)` so residual-stream variance does not explode with depth `L`. That works naturally under SGD, where gradient steps scale proportionally with parameter magnitude.

`AdamW` is not SGD. Because AdamW normalizes updates by the element-wise second moment `√v_t`, every coordinate step has magnitude `O(η)` regardless of initial weight RMS `σ_0`. Reducing `σ_0` by `1 / √(2L)` without scaling `η` by the same factor inflates the relative update `‖ΔW‖_F / ‖W_0‖_F` on residual-output projections by **`√(2L)`** (`5.657×` for `L = 16`).

Scaling residual-output learning rates to **`η_out = η / √(2L)`** restores exact ratio invariance `η_out / σ(W) = η / σ_in` across every layer.

![Figure 1 — The depth_scale × AdamW √(2L) Rank-Collapse Theorem across 36 Dense and MoE runs](/img/seed-crystal/fig1_rank_collapse_and_displacement.svg)

---

## Factorized Step-0 Geometry (`AxialCrystal-v2`)

Once RMS scale and μP learning-rate ratios are held strictly constant, we factorize Step-0 geometry into four clean binary switches in standalone PyTorch ([axial_crystal_init.py](https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark/blob/main/code/axial_crystal_init.py)):

- **Target RMS (matching PyTorch `nn.Linear`):** `σ(W) = 1 / √(3 · d_in · 2L)` for `W ∈ R` when `use_depth_scale=True`, and `σ(W) = 1 / √(3 · d_in)` otherwise.
- **Depth-Matched μP LR (`mup_lr`):** `η_out = η / √(2L)` for `W ∈ R`.
- **Haar-Uniform Stiefel Isometric Frames (`use_stiefel`):** Reduced QR `Z = Q R` with Mezzadri sign normalization `diag(R) ≥ 0`, rescaled to exact RMS `σ(W)` (`r_eff = 1.000` vs. `~0.607` for random Gaussian).
- **Row-Wise SwiGLU `up ⊥ gate` (`use_swiglu_orth`):** Per-row Gram–Schmidt projection preserving original row norm (`mean |cos| < 10⁻⁷`).
- **Symmetric Löwdin MoE Expert Decorrelation (`use_lowdin_moe`):** `X_orth = G^(−1/2) X̂` on the `E × E` normalized expert Gram matrix, preserving exact RMS and permutation symmetry across experts.

To keep spectral rank metrics unified across every stage, we compute the **energy-entropy effective spectral rank**:

> `r_eff(W) = exp(−∑_k p_k ln p_k) / min(m, n)`, where `p_k = σ_k² / ∑_j σ_j²`

---

## Stage P0 (`0.60B` Sparse MoE, `A100-40GB`, `250` Steps)

Controlling explicitly for matched Step-0 RMS and `μP` (`16.38M` identical tokens, `seed_crystal_ablation_v1.json`):

| Arm (`0.60B` 16L MoE, `μP lr_out`) | `Δ neut_ce` | `Δ multi_ce` | `Δ code_ce` | `Δ SPAN AUC` | `LAST off\|cos\|` Rel | `o_proj` Rank (`0 → 250`) |
|---|---:|---:|---:|---:|---:|---|
| `Arm4_Gauss_MuP` *(Control)* | `0.0000` (`2.077`) | `0.0000` (`5.950`) | `0.0000` (`1.939`) | `0.0000` (`0.933`) | `+0.0%` (`0.453`) | `0.607 → 0.585` |
| **`Arm5_Stiefel_MuP`** *(`Stiefel` only)* | **`−0.0478` (`2.029`)** | **`−0.0291` (`5.921`)** | **`−0.0568` (`1.882`)** | **`+0.0283` (`0.961`)** | `−59.5%` (`0.183`) | **`1.000 → 0.874`** |
| `Arm6_SwiGLU_Lowdin_MuP` | `+0.0153` (`2.092`) | `+0.0037` (`5.953`) | `+0.0161` (`1.955`) | `−0.0021` (`0.931`) | `−44.9%` (`0.249`) | `0.607 → 0.586` |
| `Arm2_Crystal_MuP` *(Full Crystal)* | `+0.0317` (`2.109`) | `+0.0193` (`5.969`) | `+0.0246` (`1.963`) | `−0.0041` (`0.929`) | **`−71.6%` (`0.128`)** | `1.000 → 0.867` |

![Figure 2 — Stage P0 Factorized Causal Trajectory Beyond μP on 0.60B Sparse MoE](/img/seed-crystal/fig2_stage_p0_crossover.svg)

---

## Stage P1 v2 (Public `FineWeb-Edu` / `WikiText-103`, Iso-FLOP Dense vs. MoE, `36/36` Runs)

To verify everything on a 100% public, reproducible benchmark, we ran **6 arms × 3 seeds (`101`, `202`, `303`) × 1,000 WSD steps** (`12.29M` tokens/run, `lr = 1e-3`, `L = 16`, `49.82M` matched active non-embed params) across both **Dense (`75.56M`)** and **Sparse MoE (`168.51M`, `8` experts top-2)** on a single Colab `NVIDIA L4` (`15.20 CU`, `21,803s`):

| Arm (`3` Seeds × `1,000` Steps, `L=16`) | Dense `val_bpb` (`val_nll`) | Dense `o_proj` Rank / Disp | MoE `val_bpb` (`val_nll`) | MoE `o_proj` Rank / Disp | MoE Router `H_norm` Last |
|---|---|---|---|---|---:|
| `gauss_flat` | `2.1242 ± 0.0078` (`6.9553`) | `0.3028` / `0.968×` | `2.1108 ± 0.0098` (`6.9114`) | `0.2963` / `0.979×` | `0.8429` |
| **`gauss_depth_flat`** *(Trap)* | `2.1020 ± 0.0110` (`6.8826`) | **`0.1033`** / **`5.508×`** | `2.0882 ± 0.0091` (`6.8373`) | **`0.1003`** / **`5.672×`** | `0.8623` |
| `gauss_mup` | **`2.0587 ± 0.0020`** (`6.7408`) | `0.3674` / `0.964×` | `2.0460 ± 0.0018` (`6.6993`) | `0.3554` / `0.983×` | `0.7731` |
| `stiefel_mup` | `2.0636 ± 0.0085` (`6.7569`) | `0.4439` / `0.962×` | `2.0468 ± 0.0044` (`6.7020`) | **`0.4337`** / `0.984×` | `0.8135` |
| `swiglu_lowdin_mup` | `2.0588 ± 0.0051` (`6.7411`) | `0.3668` / `0.964×` | `2.0451 ± 0.0020` (`6.6962`) | `0.3564` / `0.983×` | **`0.8783`** |
| `crystal_mup` | `2.0653 ± 0.0080` (`6.7623`) | **`0.4451`** / `0.965×` | **`2.0429 ± 0.0100`** (`6.6889`) | `0.4314` / `0.985×` | `0.7863` |

![Figure 3 — Iso-FLOP Pareto Frontier: Validation BPB vs. o_proj Spectral Rank](/img/seed-crystal/fig3_stage_p1_pareto.svg)

![Figure 4 — Functional vs. Geometric Basin Scope and Per-Seed MoE Router Entropy](/img/seed-crystal/fig4_basin_divergence_and_router_entropy.svg)

### Honest Caveats (What This Does and Does Not Prove)

- **Matched-μP NLL ties at `75M–168M` / `1,000` steps:** On the public benchmark, μP drives the major perplexity gain over flat LR; *within* matched μP, next-token BPB overlaps within 3-seed standard deviation on Dense (`2.0587–2.0653`) and MoE (`2.0429–2.0468`), even though Stiefel frames retain `+20.8%–22.0%` higher `o_proj` rank and `+14.9%–18.8%` higher `q_proj` rank at zero per-step overhead.
- **Unadjusted Rand Index vs. Chance-Corrected `ARI`/`NMI`:** Earlier pilot runs used unadjusted co-routing Rand Index, which for `E = 16` balanced experts already has an expected random baseline of `0.8828`. Switching to Hubert–Arabie `ARI` and `NMI` in Stage P1 v2 shows that within matched μP, functional logits converge to the same basin (`CKA Last = 0.939–0.947`, `JS = 0.041–0.047`) while weight spectra and modest MoE routing differences persist.
- **Router load balancing matters:** Stage P1 v2 intentionally ran *without* auxiliary router load-balance loss. `crystal_mup` achieved balanced last-layer routing on two seeds (`H_norm = 0.916`, `0.915`) but dipped on seed `101` (`0.527`, `max_share = 0.605`). Pairing Full Crystal with auxiliary-loss-free router load-balance bias is essential for production MoE pretraining.
- **Horizon & optimizer scope:** All completed runs are short-horizon (`250–1,000` steps) under plain `AdamW`. Testing deeper `24L` models (`√(2L) = 6.93×`) and composability with per-step orthogonal optimizers (`NorMuon` / `8-bit Muon`) is our immediate next step.

---

## What Happens Next: OpenWALDO Upstream PRs & Kvasir v3 Collaborative Pretraining

Inspecting [openwaldo/waldo](https://github.com/openwaldo/waldo) (`main`, `2026-12-16`) showed that both its PyTorch/TorchTitan and MLX workers currently implement `architecture.initialization: "depth-scaled"` (`std = 0.02 / √(2L)`) paired with a flat `AdamW` LR — hitting this exact rank-collapse trap. We are preparing clean, DCO-signed upstream PRs for `openwaldo/waldo` and `openwaldo/fetchers` covering depth-matched μP output LR, optional `stiefel-depth-scaled` / `axial-crystal` Step-0 init, native Sparse-MoE compose & routing telemetry (ADR 0092), `NorMuon` upgrades, and permissive corpus recipes.

In parallel, we have published our next-generation pretraining architecture as an open, in-progress RFC — **[Kvasir v3 Cognitive Core (`OpenFlowLabs/kvasir-v3-cognitive-core`)](https://huggingface.co/OpenFlowLabs/kvasir-v3-cognitive-core)** — designed for **`16–24 GB` GPUs** (`4.6–10.4 GB` training VRAM) so contributors can pool decentralized compute via OpenWALDO's deterministic corpus slices (`ADR 0086`) and common-ancestor lineage merging (`ADR 0084` / `ADR 0085`).

- **Read the interactive paper:** <https://huggingface.co/spaces/OpenFlowLabs/seed-crystal-paper>
- **Download standalone code & raw JSON receipts:** <https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark>
- **Join the Kvasir v3 RFC & OpenWALDO compute-pooling discussion:** <https://huggingface.co/OpenFlowLabs/kvasir-v3-cognitive-core/discussions>

---

## References

1. Andrew M. Saxe, James L. McClelland, and Surya Ganguli. *Exact solutions to the nonlinear dynamics of learning in deep linear neural networks*. ICLR 2014 (`arXiv:1312.6120`).
2. Lechao Xiao, Yasaman Bahri, Jascha Sohl-Dickstein, Samuel S. Schoenholz, and Jeffrey Pennington. *Dynamical Isometry and a Mean Field Theory of CNNs*. ICML 2018 (`arXiv:1806.05393`).
3. Asher Trockman and J. Zico Kolter. *Mimetic Initialization of Self-Attention Layers*. ICML 2023 (`arXiv:2305.09828`).
4. Francesco Mezzadri. *How to generate random matrices from the classical compact groups*. Notices of the AMS, 54(5):592–604, 2007 (`arXiv:math-ph/0609050`).
5. Greg Yang et al. *Tensor Programs V: Tuning Large Neural Networks via Zero-Shot Hyperparameter Transfer*. NeurIPS 2022 (`arXiv:2203.03466`).
6. Greg Yang, James B. Simon, and Jeremy Bernstein. *A Spectral Condition for Feature Learning*. 2024 (`arXiv:2310.17813`).
7. Jeremy Bernstein and Laker Newhouse. *Modular Duality in Deep Learning*. 2024 (`arXiv:2410.21265`).
8. *Diversifying Mixture-of-Experts with Orthogonal Optimizer*. 2023 (`arXiv:2310.09762`).
9. Bo Feng et al. *OMoE: Diversifying Mixture of Low-Rank Adaptation by Orthogonal Optimizer*. 2025 (`arXiv:2501.10062`).
10. Jingyuan Liu et al. *Muon is Scalable for LLM Training*. 2025 (`arXiv:2502.16982`).
11. Noah Amsel, David Persson, Christopher Musco, and Robert M. Gower. *The Polar Express: Optimal Matrix Sign Methods and Their Application to the Muon Algorithm*. 2025 (`arXiv:2505.16932`).
12. Zichong Li et al. *NorMuon: Making Muon More Efficient and Scalable*. 2025 (`arXiv:2510.05491`).
13. Simon Kornblith, Mohammad Norouzi, Honglak Lee, and Geoffrey Hinton. *Similarity of Neural Network Representations Revisited*. ICML 2019 (`arXiv:1905.00414`).
14. Lawrence Hubert and Phipps Arabie. *Comparing Partitions*. Journal of Classification, 2(1):193–218, 1985.
15. Lean Wang et al. *Auxiliary-Loss-Free Load Balancing Strategy for Mixture-of-Experts*. 2024 (`arXiv:2408.15664`).
