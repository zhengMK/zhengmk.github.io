---
title: "Radius: Gradient Sparsification for Data-Parallel Training"
summary: "Top-k gradient sparsification that reuses indices for hundreds of steps. 1.19× end-to-end speedup on GPT-2.0B with 64 A100 GPUs. *MLSys 2025.*"
tags:
- LLM Training
date: "2025-05-12T00:00:00Z"

# Order in the Projects section. Lower numbers come first.
weight: 20

authors:
- admin
- Zhao Zhang

links:
- name: Proceedings
  url: https://proceedings.mlsys.org/paper_files/paper/2025/hash/54dd9e0cff6d9214e20d97eb2a3bae49-Abstract-Conference.html
- name: Paper page
  url: publication/radius-range-based-gradient-sparsity-for-large-foundation-model-pre-training/

# `featured.png` is the image on the home page card.
# `preview_only` hides it from the page header, because the page body shows it with a caption.
image:
  focal_point: Smart
  preview_only: true
---

Radius is a gradient compression algorithm for data-parallel LLM pretraining. It is implemented in Megatron-LM.

{{< figure src="featured.png" caption="How often gradients rank in the top 1% by magnitude between steps 80,000 and 84,000 of GPT-355M pretraining. A small share of them is selected at almost every step." >}}

- During GPT pretraining, top-k gradient indices become relatively stable after the first 15–20% of training. Radius reuses these indices for hundreds of steps.
- GPUs all-reduce the selected gradient values without exchanging indices.
- On 64 A100 GPUs, GPT-2.0B trains 1.19× faster end to end, with downstream accuracy preserved.
