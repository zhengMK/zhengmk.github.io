---
title: "SCAPE: Sparse Communication for LLM Pretraining"
summary: "Sparse AdamS with error feedback in Megatron-LM. 1.88× per-step speedup over dense AdamS for Llama-1.8B on 32 GB200 GPUs at 50 Gbps. *Under review at IEEE TPDS.*"
tags:
- LLM Training
date: "2026-07-02T00:00:00Z"

# Order in the Projects section. Lower numbers come first.
weight: 10

authors:
- admin
- Junlin Chen
- Haotian Xie
- Zhao Zhang

links:
- name: arXiv
  url: https://arxiv.org/abs/2607.01678
- name: Paper page
  url: publication/scape-accurate-and-efficient-llm-training-with-extreme-sparse-communication/

# `featured.png` is the image on the home page card.
# `preview_only` hides it from the page header, because the page body shows it with a caption.
image:
  focal_point: Smart
  preview_only: true
---

SCAPE reduces communication in LLM pretraining with sparse synchronization in the AdamS optimizer. It is implemented in Megatron-LM.

{{< figure src="featured.png" caption="The scaling bottleneck that SCAPE targets. Llama-500M and Llama-1.8B are trained with the Megatron-LM distributed optimizer on GH200 GPUs, without SCAPE." >}}

- At each step, workers use a shared seed to sample 10% of the first-moment entries, so no indices are exchanged. Error feedback keeps track of what was not sent.
- On 32 GB200 GPUs at 50 Gbps, Llama-1.8B runs 1.88× faster per step than with dense AdamS. Including warmup, the estimated end-to-end speedup is 1.63×.
- Validation loss is 2.098, versus 2.103 for dense AdamS.
