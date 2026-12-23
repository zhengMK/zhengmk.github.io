---
title: "Broken Symmetry in BF16 Attention"
summary: "Why FlashAttention gradients blow up late in training, and GProj, a correction that brings gradient error on par with FP32 attention for 4.7% more time per step. *ICLR 2027.*"
tags:
- LLM Training
date: "2026-09-28T00:00:00Z"

# Order in the Projects section. Lower numbers come first.
weight: 40

authors:
- Junlin Chen
- Daize Dong
- Huanwei Di
- Haolong Jia
- Jiawei Wu
- Haotian Xie
- admin
- Yang Li
- Leshang Chen
- Huishu Wang
- Eric P. Xing
- Hongyi Wang

links:
- name: arXiv
  url: https://arxiv.org/abs/2609.34272
- name: Paper page
  url: publication/broken-symmetry-in-bf16-attention-why-flashattention-gradients-blow-up-late-in-training/

# `featured.png` is the image on the home page card.
# `preview_only` hides it from the page header, because the page body shows it with a caption.
image:
  focal_point: Smart
  preview_only: true
---

Training with FlashAttention-3 in BF16 can look healthy for billions of tokens before its gradients blow up. This project traces the cause and corrects it.

{{< figure src="featured.png" caption="(1) The BF16 cast leaks the mean key into the query gradient. (2) Without GProj, the error grows with the key offset, even when the forward pass is exact. (3) FlashAttention-3 (FA3) blows up late in training, and GProj does not." >}}

- When pretraining a 450M-parameter transformer, training was healthy for 25B tokens. Then the gradient norm grew a thousandfold, and the loss ended 0.2 nats above FP32 attention.
- Part of the cause is a known fused multiply-add in the forward softmax. The rest comes from rounding the score gradient to BF16. Its rows no longer sum to zero, which leaks the mean key into the query gradient.
- GProj restores the zero sum with two rank-one corrections per row. It cuts the remaining median query and key gradient errors from 219% and 13% to 0.34% and 0.37%, on par with FP32 attention, for 4.7% more time per training step.
