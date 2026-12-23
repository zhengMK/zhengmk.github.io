---
title: "GBQ-C: Gradient Quantization for the Muon Optimizer"
summary: "4-bit gradient quantizer that limits error amplification in Muon's orthogonalization. 1.70× per-step speedup over uncompressed Megatron-LM for Mistral-Small-22B on 256 GB200 GPUs. *Under review.*"
tags:
- LLM Training
date: "2026-12-23T00:00:00Z"

# Order in the Projects section. Lower numbers come first.
weight: 30

# `featured.png` is the image on the home page card.
# `preview_only` hides it from the page header, because the page body shows it with a caption.
image:
  focal_point: Smart
  preview_only: true
---

GBQ-C compresses gradient communication for LLM training with the Muon optimizer. It is implemented in Megatron-LM.

{{< figure src="featured.png" caption="GBQ (top) and direct quantization (bottom). Direct quantization has 1.5–2.1× the gradient error of GBQ, and 35–49× its error in the Muon update after orthogonalization." >}}

- A 4-bit quantizer tracks the top 128 singular directions of each layer's gradients to limit error amplification during Muon's orthogonalization. It is paired with 1-bit weight updates.
- BF16 reductions within nodes are combined with compressed all-to-all communication across nodes. A CUDA kernel fuses the basis transform and encoding, which avoids writing intermediate results to GPU memory.
- On 256 GB200 GPUs, Mistral-Small-22B runs 1.70× faster per step than with uncompressed Megatron-LM.
- On Llama-1.2B, validation perplexity is 7.88, versus 7.87 without compression.
