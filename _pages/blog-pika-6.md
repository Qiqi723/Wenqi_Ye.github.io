---
layout: default
permalink: /blog/pika-6/
title: "The 34.8 seconds I couldn't credit to sparse attention"
excerpt: "A four-second video took five minutes less to generate on my M4. Two dense steps changed how I read that result."
header:
  image: "https://qiqi723.github.io/Wenqi_Ye.github.io/images/pika-6-m4.png"
---

<article id="main" class="page__content" style="max-width: 43em; margin: 2em auto; padding: 0 1.15em;" markdown="1">

[Blog](https://qiqi723.github.io/Wenqi_Ye.github.io/blog/) &nbsp; / &nbsp; Wenqi Ye &nbsp; · &nbsp; December 31, 2026

# The 34.8 seconds I couldn't credit to sparse attention

I asked a 16 GB Mac to generate four seconds of a golden retriever running on a beach. With dense attention, the job took **40 minutes**. With my sparse attention implementation, it took **34 minutes and 43 seconds**.

Then I checked the first two denoising steps. My code kept attention dense in both runs, yet the sparse run was already **34.8 seconds ahead**. How much of the five-minute gap could I credit to the change?

![Two stacked bars compare denoising times in seconds. Steps 1–2 took 672.4 versus 637.6. Steps 3–6 took 1,401.8 versus 1,118.3.](https://qiqi723.github.io/Wenqi_Ye.github.io/images/pika-6-m4.png)

## What I changed in Metal

I work on [Splash](https://github.com/incoai/splash), an open-source inference engine for Apple silicon. In my experimental build, MiniMax-H3's Pika-6 model denoises a video in six steps. Dense attention considers all 224 video blocks for each query. I wanted to spend less time on distant blocks without losing their influence altogether.

In steps 3 through 6, I score the blocks for each eligible query. I use the mean score plus 0.7 standard deviations as a cutoff, keep nearby blocks in space and time, and apply limits on how many blocks to retain. In this run, those queries kept **27 to 112 of 224 blocks** for full attention. I use the centroids of skipped blocks to estimate their contribution and add it back as a residual.

The first two transformer blocks of each step and the QKFIX layers stay dense. The model weights and the video decoder stay the same. [See the implementation I timed.](https://github.com/Qiqi723/splash-pika6-sparse/commit/f1f29df559abea14bbdfb8ea3ebeb55ed5052ef6)

I also proposed [an opt-in version for upstream Splash](https://github.com/incoai/splash/pull/1368). The timings below come from the M4 experiment linked above.

## Reading the timing logs

On December 14, I ran the sparse version first, waited about three minutes, then started a fresh server for the dense run. I used the same 8-core M4 GPU, build, 4-bit text encoder, prompt and seed (42). Both jobs produced 107 frames at 832 × 480 with audio.

| Elapsed time | Dense | Sparse |
|:---|---:|---:|
| Server job | 2,400.1 s | 2,082.6 s |
| Denoising | 2,076.2 s | 1,758.2 s |
| VAE core decode | 310.2 s | 308.1 s |

Server time excludes startup and includes denoising and decoding. The figure uses individual step timers, which exclude some overhead captured by the full denoising timer.

The sparse job took **13.2% less time overall** and **15.3% less time in denoising** in this one comparison. The VAE timings differed by just 2.1 seconds. The largest gap, 283.5 seconds, came during the four steps where the sparse path could run.

Why not just subtract 34.8 seconds from the total? That assumes the gap from other causes stopped growing after step two. With one run per version, I can't tell how the gap would have changed if both had stayed dense.

## Would I choose the faster clip?

The clips look different. Across all 107 frames, the sparse output averaged 19.34 dB PSNR and 0.7451 luma SSIM against the dense output. Those scores measure similarity. For this prompt, I'd also want to know whether the dog's legs move naturally and whether the motion stays consistent as it crosses the frame.

[Watch the dense clip](https://github.com/Qiqi723/splash-pika6-sparse/blob/main/experiments/2026-12-14-m4-480p/Dense.mp4) · [Watch the sparse clip](https://github.com/Qiqi723/splash-pika6-sparse/blob/main/experiments/2026-12-14-m4-480p/B.mp4) · [Inspect the paired logs](https://github.com/Qiqi723/splash-pika6-sparse/tree/main/experiments/2026-12-14-m4-480p)

My next test would alternate which version runs first, repeat the same scenes with matched seeds, and have viewers compare clips without knowing which version made them. I'd keep the first two steps dense as a check on run-to-run variation.

---

I'm a Computer Engineering M.S. student at UC San Diego looking for a **Summer 2027 U.S. internship** in software engineering, ML systems or inference. If you're working on making models faster on real devices, [let's talk on LinkedIn](https://www.linkedin.com/in/wenqi-ye-b30638443/).

[More of my work](https://qiqi723.github.io/Wenqi_Ye.github.io/) · [Experiment repository](https://github.com/Qiqi723/splash-pika6-sparse)

</article>
