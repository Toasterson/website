---
title: "Does Step-0 Geometry Actually Matter? Catching an AdamW Trap in Transformer Init"
type: post
date: 2026-12-16
summary: "While doing Halo competitions and researching Jungian archetypes from psychology, starting LLMs from pure random noise felt off compared to how human minds crystallize early from genes and epigenetics. Testing structured Step-0 geometry across 44 runs showed those first steps shape early archetype separation, and turned up a −72% AdamW rank-collapse bug I could fix and contribute back."
tags:
  - ai
  - pretraining
  - research
  - openwaldo
layout: post.njk
---

# Does Step-0 Geometry Actually Matter?

Some real backstory first, because this did not start as a pure math exercise. While doing some competitions for Halo, I got into researching **Archetypes from psychology** (especially Carl Jung's work). I wanted to see how archetypes actually form inside a model, so models can speak and act more human. After all, that is how the human architecture works.

Looking at both Jungian psychology and human brain neuroscience, standard LLM pretraining started to sound off to me. In human development, the mind does not wake up as pure random static. Right from the start there is a kind of crystallization happening, with early structure laid down by genes and epigenetics before experience even begins shaping it. In LLMs, we do the opposite. We fill every matrix with random Gaussian noise, maybe scale the residual-branch outputs down by `1/√(2L)` like GPT-2 did, turn on `AdamW`, and never think about Step 0 again. The usual folklore says adaptive optimization washes out whatever you started with in the first few dozen steps anyway.

So I figured, why not try bringing some of that initial crystallization into pretraining? As I dug in, it turned out the earliest steps of pretraining really *do* matter for early psyche and Archetype formation. They affect how cleanly separate behavioral axes hold their shape instead of tangling together. That hunch turned into a much longer journey than I planned. I ended up running **44 controlled Dense and Sparse MoE experiments** comparing structured Step-0 geometry ("Seed Crystals") against multi-seed Gaussian controls and depth-matched Maximal Update Parameterization (μP). Along the way, chasing down why my earliest archetype-seed runs went sideways turned up real bugs I could fix and contribute back to other people.

If you want the formal scientific version with all the derivations, full tables, and references, that lives in [the full paper on Hugging Face](https://huggingface.co/spaces/OpenFlowLabs/seed-crystal-paper). You can also grab [the standalone PyTorch code and raw JSON receipts](https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark). Here on the blog, I want to walk through how the journey went, the `AdamW` trap that bit me first, what actually held up under strict ablations, and the fixes going upstream.

Grab a coffee. This turned into something much more concrete, and much more useful to open pretraining codebases, than I expected.

## The hidden trap in `1/√(2L)` depth scaling

My very first structured archetype-seed scouts did something frustrating. They shot way ahead of plain Gaussian in the first 100 steps and looked like a huge breakthrough. Then they overshot and lost half their weight rank by Step 500. Before throwing the whole idea out, I tore apart the checkpoints to see *why*. The culprit was not the structured geometry at all. It was a silent mismatch hiding in standard Transformer training setups.

GPT-2-style initialization scales residual-branch output projections (`o_proj`, `out_proj`, `down_proj`, `experts_down`) down by `1 / √(2L)` so the residual stream does not blow up as depth `L` grows. Under plain SGD, that makes total sense because gradient steps scale with parameter size.

`AdamW` is not SGD. Because `AdamW` normalizes every coordinate update by its running second moment `√v_t`, every step has magnitude roughly `O(η)` no matter how tiny the initial weights are. If you shrink the initial weight RMS `σ_0` by `1 / √(2L)` while keeping one flat scalar learning rate across the whole model, the relative update `‖ΔW‖_F / ‖W_0‖_F` on those residual output projections overshoots by a factor of **`√(2L)`**. At `L = 16` layers, `√32` is **`5.657×`**.

That showed up right to the decimal when the 36 public 1,000-step FineWeb-Edu / WikiText-103 runs came back. The flat depth-scaled arm (`gauss_depth_flat`) hit **`5.508×`** displacement on Dense and **`5.672×`** on Sparse MoE. Every other arm sat quietly at **`0.962–0.985×`**.

And what did that overshoot do to the weights? It crushed `o_proj` energy-entropy spectral rank by **`−71.9%`** on Dense (`0.1033 ± 0.0034` vs. `0.3674` under `gauss_mup`) and **`−71.8%`** on Sparse MoE (`0.1003 ± 0.0039` vs. `0.3554`). That matched what I had already seen at `0.60B` Step 500 (`0.283` vs. `0.563`).

The fix is dead simple. Match the residual-output learning rate to the depth scaling with **`η_out = η / √(2L)`** (the μP rule). That restores `η_out / σ(W) = η / σ_in` across every layer. The moment you do that, the overshoot disappears and the rank collapse vanishes. Public WikiText-103 validation loss also drops by **`−0.214 nats` (`−0.0655 BPB`)** on Dense (`6.9553 → 6.7408`) and **`−0.212` to `−0.222 nats` (`−0.0648` to `−0.0679 BPB`)** on Sparse MoE (`6.9114 → 6.6993` / `6.6889`) compared to flat Gaussian.

![Figure 1: The depth_scale x AdamW sqrt(2L) rank-collapse trap across 36 Dense and MoE runs](/img/seed-crystal/fig1_rank_collapse_and_displacement.svg)

## What stays behind once you fix the learning rate?

Once I fixed the `1 / √(2L)` learning-rate trap and locked the RMS scale across every arm, I could finally test my real question: *once μP is doing its job, does Step-0 geometry still matter?*

I did not want to mix three ideas together and guess which one moved the needle. So I split the structured initialization (`AxialCrystal-v2`, packaged as standalone zero-dependency PyTorch in [axial_crystal_init.py](https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark/blob/main/code/axial_crystal_init.py)) into four clean binary switches:

- **Target RMS matching PyTorch `nn.Linear`:** `σ(W) = 1 / √(3 · d_in · 2L)` on residual outputs when depth scaling is enabled, and `σ(W) = 1 / √(3 · d_in)` everywhere else.
- **Depth-matched μP learning rate (`mup_lr`):** `η_out = η / √(2L)` on residual output projections.
- **Haar-uniform Stiefel isometric frames (`use_stiefel`):** reduced QR (`Z = Q R`) with Mezzadri sign normalization (`diag(R) ≥ 0`), rescaled to the exact same RMS `σ(W)`. Every matrix starts at full effective spectral rank `r_eff = 1.000` instead of random Gaussian's `~0.607`.
- **Row-wise SwiGLU `up ⊥ gate` (`use_swiglu_orth`) and Symmetric Löwdin MoE expert decorrelation (`use_lowdin_moe`):** per-row Gram–Schmidt on SwiGLU gates (`mean |cos| < 10⁻⁷`, preserving row norms) plus `G^(−1/2)` whitening on the `E × E` expert Gram matrix so experts start distinct without breaking RMS or permutation symmetry.

To keep the rank measurements comparable across every stage, I tracked energy-entropy effective spectral rank everywhere:

> `r_eff(W) = exp(−∑_k p_k ln p_k) / min(m, n)`, where `p_k = σ_k² / ∑_j σ_j²`

## What actually happened across 44 runs

### Stage P0: `0.60B` Sparse MoE (`250` steps on an `A100-40GB`)

First, I ran the factorized ablation on a `0.60B` 16-layer Sparse MoE over `16.38M` identical tokens. Step-0 RMS and the μP learning-rate schedule stayed strictly locked across every arm:

| Arm (`0.60B` 16L MoE, `μP lr_out`) | `Δ neut_ce` | `Δ multi_ce` | `Δ code_ce` | `Δ SPAN AUC` | `LAST off\|cos\|` Rel | `o_proj` Rank (`0 → 250`) |
|---|---:|---:|---:|---:|---:|---|
| `Arm4_Gauss_MuP` *(Control)* | `0.0000` (`2.077`) | `0.0000` (`5.950`) | `0.0000` (`1.939`) | `0.0000` (`0.933`) | `+0.0%` (`0.453`) | `0.607 → 0.585` |
| **`Arm5_Stiefel_MuP`** *(`Stiefel` only)* | **`−0.0478` (`2.029`)** | **`−0.0291` (`5.921`)** | **`−0.0568` (`1.882`)** | **`+0.0283` (`0.961`)** | `−59.5%` (`0.183`) | **`1.000 → 0.874`** |
| `Arm6_SwiGLU_Lowdin_MuP` | `+0.0153` (`2.092`) | `+0.0037` (`5.953`) | `+0.0161` (`1.955`) | `−0.0021` (`0.931`) | `−44.9%` (`0.249`) | `0.607 → 0.586` |
| `Arm2_Crystal_MuP` *(Full Crystal)* | `+0.0317` (`2.109`) | `+0.0193` (`5.969`) | `+0.0246` (`1.963`) | `−0.0041` (`0.929`) | **`−71.6%` (`0.128`)** | `1.000 → 0.867` |

Look at `Arm5_Stiefel_MuP`. Adding just the Haar-Stiefel frames on top of μP beat the Gaussian μP control on every single metric. Loss dropped on neutral text (`−0.0478 nats`), multilingual (`−0.0291`), and code (`−0.0568`). Archetype probe separation got sharper (`SPAN AUC` `0.961` vs. `0.933`), and `o_proj` rank stayed up at `0.874` vs. `0.585`. Cross-axis interference (`LAST off|cos|`, which measures how much separate behavioral and Archetype directions bleed into each other) also fell by **`−59.5%`** (`0.183` vs. `0.453`). Full Crystal (`Arm2_Crystal_MuP`) pushed that cross-axis bleed even further down to `0.128` (`−71.6%`), with a slight early-step NLL tradeoff at 250 steps.

![Figure 2: Stage P0 factorized trajectory beyond muP on 0.60B Sparse MoE](/img/seed-crystal/fig2_stage_p0_crossover.svg)

### Stage P1 v2: `36` public runs on FineWeb-Edu and WikiText-103

I did not want the whole story resting on one internal 250-step run. So I built a 100% public, reproducible benchmark: **6 arms × 3 seeds (`101`, `202`, `303`) × 1,000 WSD steps** (`12.29M` tokens/run, `lr = 1e-3`, `L = 16`, matched `49.82M` active non-embed parameters) across both **Dense (`75.56M`)** and **Sparse MoE (`168.51M`, `8` experts top-2)**. All 36 runs finished on a single Colab `NVIDIA L4` (`15.20 CU`, ~6 hours):

| Arm (`3` Seeds × `1,000` Steps, `L=16`) | Dense `val_bpb` (`val_nll`) | Dense `o_proj` Rank / Disp | MoE `val_bpb` (`val_nll`) | MoE `o_proj` Rank / Disp | MoE Router `H_norm` Last |
|---|---|---|---|---|---:|
| `gauss_flat` | `2.1242 ± 0.0078` (`6.9553`) | `0.3028` / `0.968×` | `2.1108 ± 0.0098` (`6.9114`) | `0.2963` / `0.979×` | `0.8429` |
| **`gauss_depth_flat`** *(Trap)* | `2.1020 ± 0.0110` (`6.8826`) | **`0.1033`** / **`5.508×`** | `2.0882 ± 0.0091` (`6.8373`) | **`0.1003`** / **`5.672×`** | `0.8623` |
| `gauss_mup` | **`2.0587 ± 0.0020`** (`6.7408`) | `0.3674` / `0.964×` | `2.0460 ± 0.0018` (`6.6993`) | `0.3554` / `0.983×` | `0.7731` |
| `stiefel_mup` | `2.0636 ± 0.0085` (`6.7569`) | `0.4439` / `0.962×` | `2.0468 ± 0.0044` (`6.7020`) | **`0.4337`** / `0.984×` | `0.8135` |
| `swiglu_lowdin_mup` | `2.0588 ± 0.0051` (`6.7411`) | `0.3668` / `0.964×` | `2.0451 ± 0.0020` (`6.6962`) | `0.3564` / `0.983×` | **`0.8783`** |
| `crystal_mup` | `2.0653 ± 0.0080` (`6.7623`) | **`0.4451`** / `0.965×` | **`2.0429 ± 0.0100`** (`6.6889`) | `0.4314` / `0.985×` | `0.7863` |

Even after 1,000 aggressive `lr = 1e-3` AdamW steps, Step-0 geometry did not wash out. The Stiefel arms (`stiefel_mup` and `crystal_mup`) kept **`+20.8%–22.0%` higher `o_proj` rank** (`0.4439–0.4451` vs. `0.3674` Dense; `0.4314–0.4337` vs. `0.3554` MoE) and **`+14.9%–18.8%` higher `q_proj` rank**. Because this runs only once at Step 0, you pay **zero** per-step training overhead for it.

![Figure 3: Iso-FLOP Pareto frontier of validation BPB vs. o_proj spectral rank](/img/seed-crystal/fig3_stage_p1_pareto.svg)

![Figure 4: Functional vs. geometric basin scope and per-seed MoE router entropy](/img/seed-crystal/fig4_basin_divergence_and_router_entropy.svg)

## What this does not prove

Look, I am not going to oversell what 44 short runs prove. Four things here need to stay completely honest:

- **Within matched μP, next-token loss ties at this scale.** On the public `75.56M–168.51M` 1,000-step benchmark, μP is what buys the big perplexity drop over flat LR. *Inside* the matched-μP group, 3-seed validation BPB overlaps within standard deviation. Dense sits between `2.0587` and `2.0653` (with `gauss_mup` slightly lower on mean). MoE sits between `2.0429` and `2.0468` (with `crystal_mup` taking the lowest mean at `2.0429 ± 0.0100` and best seed `2.0316`). You get cleaner weight geometry for free, not a magic perplexity shortcut on small 1k-step runs.
- **Basin separation is narrower once you audit it properly.** Earlier pilot checks used unadjusted co-routing Rand Index, which can fool you fast. With `16` balanced experts, random chance already sits at `0.8828`. Switching to chance-corrected Hubert–Arabie `ARI` and `NMI` made the picture clear. Changing **learning-rate regimes** (flat vs. μP) genuinely splits functional basins (`CKA L0 = 0.61–0.64`, `Logit JS = 0.074–0.080` vs. within-arm null `0.82–0.87` / `0.045–0.049`). **Within matched μP**, output logits converge to essentially the same functional basin (`CKA Last = 0.939–0.947`, `JS = 0.041–0.047`), while weight spectra (`+21–22%` rank) and modest MoE routing assignments (`ARI = +0.098–0.127` vs. null `+0.159–0.197`) remain separated.
- **Do not skip router load balancing.** I intentionally ran Stage P1 v2 *without* auxiliary load-balance loss to isolate Step-0 effects. On seeds `202` and `303`, `crystal_mup` kept healthy last-layer routing (`H_norm = 0.916` and `0.915`), then dipped on seed `101` (`0.527`, `max_share = 0.605`). I still want to carry Full Crystal forward to see if cleaner initial separation helps experts specialize into stronger archetypes over long runs. Even so, pairing it with auxiliary-loss-free router load-balance bias is non-negotiable for real MoE training.
- **Short horizon and plain `AdamW`.** Everything finished so far is `250–1,000` steps under vanilla `AdamW`. I honestly do not know yet how much of this spectral head start survives at 100k+ steps, at `24L+` depth (`√(2L) = 6.93×`), or when stacked on top of per-step orthogonal optimizers like `NorMuon` / `8-bit Muon`. That is what I want to test next.

## Spotting the exact same bug in OpenWALDO

While digging through [openwaldo/waldo](https://github.com/openwaldo/waldo) (`main`) to see how to collaborate on decentralized training, I read its PyTorch/TorchTitan and MLX training workers. And there it was. Both workers implement `architecture.initialization: "depth-scaled"` (`std = 0.02 / √(2L)`) with a single flat `AdamW` learning rate, walking straight into the exact `√(2L)` rank-collapse trap I just measured.

Rather than keeping these fixes sitting in my own repo, I am upstreaming the work as clean, DCO-signed PRs to `openwaldo/waldo` and [openwaldo/fetchers](https://github.com/openwaldo/fetchers):

- Permissive corpus recipes (already open in [openwaldo/fetchers#2](https://github.com/openwaldo/fetchers/pull/2)) plus a pinned `robots.txt` domain-exclusion opt-out proposal ([openwaldo/waldo#57](https://github.com/openwaldo/waldo/issues/57)).
- Depth-matched μP residual output LR (`residual_lr_scale: depth-matched`), optional `stiefel-depth-scaled` and `axial-crystal` Step-0 init modes, and `o_proj` spectral rank telemetry.
- Native Sparse-MoE composition, active/total parameter forecasting, and routing health telemetry so OpenWALDO nodes can train Sparse-MoE models cleanly out of the box.

## An invite: pooling GPUs for Kvasir v3

Most pretraining ideas only ever get tested if you happen to sit on a huge cluster. My goal with the next Kvasir generation (the **Kvasir v3 Cognitive Core**) is the opposite. It is designed from day one to train on **`16–24 GB` GPUs** (`4.6–10.4 GB` training VRAM). That way normal folks with regular hardware can pool compute through OpenWALDO's deterministic corpus slices and common-ancestor lineage merging instead of waiting for a big lab to drop weights.

It is still very much an in-progress idea. There are no production weights yet, just an open architecture RFC, verified early experiments, and a clear roadmap. If any of this makes you want to poke at the math, try to break my results, test the OpenWALDO workers on your own GPU, or help pool compute for decentralized training:

- Read [the full scientific paper on Hugging Face](https://huggingface.co/spaces/OpenFlowLabs/seed-crystal-paper) for the formal writeup, math, and full reference list.
- Grab [the standalone code and raw JSON receipts](https://huggingface.co/datasets/OpenFlowLabs/seed-crystal-benchmark) and reproduce or falsify the numbers yourself.
- Jump into [the Kvasir v3 architecture RFC and discussions](https://huggingface.co/OpenFlowLabs/kvasir-v3-cognitive-core/discussions) if you want to help shape the architecture or pool GPUs through OpenWALDO.

*A note on process: Experiment orchestration, statistical verification, figure generation, and the heavy lifting on the formal paper were done with AI research assistance using my OpenMausBot setup (Kvasir). The hunch, the experimental gates, the architectural calls, and the opinions in this post are mine. Every single number above comes straight out of immutable Apache-2.0 JSON receipts you can verify yourself.*

Hope to talk to some folks on Socials and email.

-- Toasty
