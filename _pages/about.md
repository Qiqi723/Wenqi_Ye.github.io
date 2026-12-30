---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am an M.S. student in Computer Engineering at the **University of California, San Diego**, advised by [Prof. Zhijian Liu](https://zhijianliu.com). My research on [Splash](https://github.com/incoai/splash), [Inco AI](https://inco.ai)’s open-source inference engine for Apple silicon, focuses on speculative decoding and recurrent state management for language models. I also optimize sparse attention and Metal kernels for video generation.

I received my B.Eng. in Electronic Information Engineering from the joint program of UESTC and the University of Glasgow.

**I am looking for ML systems / inference engineering internships.** [CV (PDF)](files/Wenqi_Ye_Resume.pdf) · [Email](mailto:w4ye@ucsd.edu) · [GitHub](https://github.com/Qiqi723)

News
======

- **Dec 2026** — In a [Pika-6 experiment on M4](#pika-6), a 480p video job took 34 min 43 s with sparse attention versus 40 min with dense attention. This was one matched pair of runs.
- **Nov 2026** — Our [MiniMax-H3 showcase](https://h3-showcase.pages.dev/) shows text/image/video-to-video with audio running on a single 48 GB MacBook Pro.
- **Oct 2026** — Integrated [ReplaySSM](https://arxiv.org/abs/2610.13778) into Splash's Gated DeltaNet decode path.
- **Sep 2026** — Started my M.S. at UC San Diego and began research on [Splash](https://github.com/incoai/splash).
- **Feb 2026** — [DiffuCell](https://doi.org/10.1016/j.engappai.2025.113507) published in *Engineering Applications of Artificial Intelligence*.
- **Sep 2025** — My first-author paper on multi-active-IRS wireless networks appeared at IEEE PIMRC 2025.

Open Source Research
======
{: #open-source-contributions}

### [Splash](https://github.com/incoai/splash)｜[Inco AI](https://inco.ai) - AI infra Researcher
{: #splash--llm-inference-and-video-generation}
*LLM inference and video generation · Sep 2026 – Present · [My pull requests](https://github.com/incoai/splash/pulls?q=is%3Apr+author%3AQiqi723)*

#### ReplaySSM for Gated DeltaNet speculative decoding

Hybrid models such as Qwen3.5/3.8 mix full attention with Gated DeltaNet (GDN) layers, whose recurrent state is a large matrix per head. During speculative decoding the target model verifies a block of draft tokens and may reject a suffix, so the state must be recoverable. Splash's baseline stores the full GDN state directly, with two state cells per lane: one committed, one being written. I integrated [ReplaySSM](https://arxiv.org/abs/2610.13778), which instead keeps **one checkpoint plus the accepted rank-1 updates** (k, u, α) and simply drops the records of rejected drafts.

Setup: Qwen3.5-4B target with a DFlash2 draft, FP32 GDN state, 8-row verify blocks, Apple M4 (16 GB).

- **Single checkpoint.** Accepted records are folded into the checkpoint inside the next round's fused GDN kernel, so there is no separate full-state flush pass after acceptance. That old pass cost 0.98 ms at batch 1 and 4.12 ms at batch 4 and was purely bandwidth-bound (about 93–98 GiB/s).
- **Correctness.** A bug that first looked like numerical drift at larger record windows turned out to be a cross-threadgroup race on the record ring: a flush round overwrote slot 0 while other GDN layers were still reading it. I fixed it by writing tentative records to a separate staging tail and promoting only the accepted prefix after all layers finish. Afterwards, token traces matched the baseline on **1,920/1,920 rows** across clean ABBA runs at batch 1–4, record windows 8/16/32/64 all passed strict traces, and the full engine regression suite passed.
- **Speed.** Full decode cycles are on par with the baseline (B1: 52.73 → 52.93 ms; B4: 188.56 → 188.86 ms), within the ~1 ms run-to-run noise. GDN is only about 3.4% of a Qwen3.5-4B cycle, so the main gain is memory, not speed.
- **Memory.** Per-lane GDN state drops from 141 MiB to 92 MiB. Net of the extra record ring and workspace, the reported total falls by **162 MiB at batch 4**. My capacity model predicted 161.81 MiB (measured 161.77 MiB) and projects net savings for larger models:

| Model | Checkpoint per lane | Net saving at B4 | Net saving at B16 |
|---|---:|---:|---:|
| Qwen3.5-4B | 48 MiB | 162 MiB | 647 MiB |
| Qwen3.6-35B-A3B | 60 MiB | 202 MiB | 809 MiB |
| Qwen3.8-27B | 144 MiB | 491 MiB | 1.92 GiB |

- **Record window sweep.** Larger windows write the checkpoint less often, but each round must replay more records, so GDN time grows (B4: 6.6 ms at window 8 vs. 22.1 ms at window 64). Window 8 is the current choice; output-only replay is the next step to remove the O(window) re-scan.

#### MiniMax-H3 video generation with audio on Metal

Splash runs [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) text-, image- and video-conditioned video generation with sound on one Mac, using an int8 Metal engine. My work focuses on the quality models VDN-8 and Pika-6.

##### Pika-6 on Apple M4
{: #pika-6}

I implemented and tested a training-free sparse attention variant in my own research build of Splash. The first two of six denoising steps use dense attention. In later steps, I keep the first two transformer blocks and QKFIX layers dense. For the remaining eligible layers, I select video blocks per query using the mean score plus 0.7 standard deviations. I always retain the local spatial and temporal neighborhood. A centroid-based residual approximates how skipped blocks affect the output.

**December 14, 2026 · One matched pair of runs.** I used the same build, prompt and seed on a 16 GB Apple M4. Both requests specified four seconds of 832 × 480 video with audio and produced 107 frames. Server time excludes startup.

| Stage | Dense | Sparse | Time saved |
|---|---:|---:|---:|
| Full server job | 40 min 00 s | 34 min 43 s | **13.2%** |
| Denoising | 2,076.2 s | 1,758.2 s | **15.3%** |
| VAE core decode | 310.2 s | 308.1 s | 2.1 s |

The VAE timing anomaly from an earlier test did not recur. I ran sparse first, and even the two dense steps were faster in that run. The observed difference therefore cannot be attributed entirely to sparsity. The videos differed visually. I plan to reverse the run order, compare more scenes, and test 768p on M5 before drawing conclusions about speed or quality.

##### Other video work

- **Block-level cancellation.** Cancel used to be checked only between denoising steps, so a cancelled 15 s job could hold the GPU for about 220 s. The DiT now checks before each of its 50 blocks and the VAE before each temporal clip. It waits for in-flight GPU work and returns weight-stream slots so the SSD reader cannot deadlock, which bounds the wait to about one block (~4 s).
- **Results on a 48 GB M5 Pro** (from the [showcase](https://h3-showcase.pages.dev/); peak memory of the largest process):

| Task | Splash | Other Mac apps |
|---|---|---|
| Reference image, 832×480, 15 s | Pika-6: 967 s, 10.1 GB | FreeVideo: 1,834 s, 42.2 GB |
| Reference voice, 832×480, 5 s | Pika-6: 582 s, 9.1 GB | mlx-serve: 1,447 s, 38.7 GB |
| Reference video, 832×480, 10 s | Pika-6: 1,908 s, 12.9 GB | mlx-serve: 2,842 s, 46.3 GB |
| Text to video, 1344×768, 10 s | VDN-8: 1,275 s, 12.7 GB | FreeVideo: 1,645 s, 44.4 GB |
| First frame to video, 1344×768, 8 s | VDN-8: 1,134 s, 11.1 GB | FreeVideo: 1,477 s, 43.4 GB |

Work Experience
======

### Transcomputing — AI Inference Engineer
*Jun 2026 – Sep 2026*

Deployed the Qwen3-VL-4B vision encoder on the company's proprietary AI accelerator (Step4Edge / TopsInference stack).

- Implemented the full ViT execution path: patch and position embedding, layer normalization, multi-head attention, MLP, transformer blocks, spatial downsampling and the multimodal projector.
- Extended checkpoint conversion and loading for the vision weights (`patch_embed`, `position_embed`, `vblk.*`, `downsample`, `mm_model.s_proj`).
- Integrated context-stage multimodal fusion: `pixel_values` of shape [B, 720, 720, 3] become image embeddings [B, 529, H], placed at the image-token positions of the text sequence.
- Built an end-to-end validation and debugging pipeline across model construction, checkpoint preparation, generation, the model runner and example scripts.

### Tsingmao Intelligence — Research Intern
*EAGLE-3 speculative decoding on vLLM · Feb 2026 – May 2026*

I studied when speculative decoding improves throughput for DeepSeek-R1-Distill-Llama-8B. I modeled speedup using tokens generated per round and the time each round took.

- **Performance modeling.** In a linear regression on 60 runs, adding request concurrency and draft tree size to token acceptance rate raised in-sample R² from **0.02 to 0.79**.
- **Profiling and evaluation.** I traced drafting, verification and rejection sampling with PyTorch Profiler and Nsight Systems. I measured speedups on prompts from HumanEval, MBPP, GSM8K, MATH, MT-Bench and Alpaca.
- **Serving performance.** I compared 12 draft configurations at six concurrency levels on HumanEval. At 128 concurrent requests, a two-token chain delivered **23.9% higher output throughput** (3,766 to 4,666 tokens/s) and **16.1% lower time per output token** (29.22 to 24.53 ms) than a six-node tree.

Research Experience
======

### [DiffuCell](https://doi.org/10.1016/j.engappai.2025.113507): cell localization with diffusion models
*Algorithm Engineer · Advisor: [Prof. Ruxiang Xu](https://www.med.uestc.edu.cn/info/1310/2343.htm), UESTC*

- Reformulated density-map regression as recovering narrow-kernel density maps from Gaussian noise, which avoids background-noise accumulation and unstable gradients under sparse supervision.
- Designed Attention Map Guidance: intermediate U-Net self-attention maps combined with Gaussian-blurred masks guide denoising toward low-contrast and ambiguous cells.
- Fused repeated samples with SSIM-based ranking and a dynamic rejection radius; outperformed baselines on three datasets with **93.6% precision and 91.5% F1** on the Nuclei grading test set.

![cell](./images/cell.png)

### Earlier research in wireless communications

**Multi-active-IRS aided wireless networks** · Advisors: [Prof. Weidong Mei](https://faculty.uestc.edu.cn/meiweidong/zh_CN/index.htm) and Prof. Zhi Chen, UESTC · from Mar 2024

- Modeled an all-active intelligent reflecting surface (IRS) network and showed in simulation where active IRSs outperform passive ones.
- Designed an IRS-user association algorithm for the downlink that approximates the optimum with polynomial complexity. Published at IEEE PIMRC 2025 (first author).

![MAP4](./images/MAP4.png)

**RF-3DGS: wireless channel modeling** · Advisor: [Prof. Haijian Sun](https://esi.uga.edu/), University of Georgia · from May 2025

- Represented the radio-frequency field by combining visual and radio data, with an active view-selection mechanism that helps Gaussian Splatting models in both sparse- and dense-view regimes.

![3DGS](./images/3DRF.png)

Publications
======

- **Wenqi Ye**, Weidong Mei, Dong Wang, and Zhi Chen. "[Multi-Active-IRS-Aided Wireless Network: Performance Analysis and IRS-User Association](https://doi.org/10.1109/PIMRC62392.2025.11275082)." *IEEE International Symposium on Personal, Indoor and Mobile Radio Communications (PIMRC)*, 2025. **First author.**
- Wei Liu, Chao Xu, Ying Yuan, **Wenqi Ye**, Huan Xiong, Wenqiao Qiu, Lili Guo, Xinda Li, XuLong Li, and Ruxiang Xu. "[Improving Cell Localization with Attention-Guided Diffusion Models](https://doi.org/10.1016/j.engappai.2025.113507)." *Engineering Applications of Artificial Intelligence*, vol. 165, 2026.

Honors
======

- Mathematical Contest in Modeling (MCM), Finalist (top 1%)
- UESTC Second-Class Scholarship (top 20%)
- UESTC Academic Progress Award (top 3%)

Skills
======

- **Languages:** Python, C++, Metal Shading Language, MATLAB
- **Inference systems:** Splash (Metal on Apple silicon), vLLM, TopsInference / Step4Edge
- **Topics:** speculative decoding (EAGLE, DFlash), Gated DeltaNet / SSM inference, video diffusion (DiT, VAE), sparse attention, quantization
- **Tools:** PyTorch Profiler, Nsight Systems, Metal shader validation, Git
