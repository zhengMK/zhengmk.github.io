---
title: "PHOENIX: Resilient LLM Training with Hot-Swapping"
summary: "Replaces failed nodes with spares at runtime, without terminating the job. Zero checkpoint overhead and recovery in under 40 seconds, on up to 512 A100 GPUs. *IPDPS 2027.*"
tags:
- LLM Training
date: "2026-07-02T00:00:00Z"

# Order in the Projects section. Lower numbers come first.
weight: 50

authors:
- Haotian Xie
- Junlin Chen
- admin
- Lishan Yang
- Zhao Zhang

links:
- name: arXiv
  url: https://arxiv.org/abs/2607.01646
- name: Paper page
  url: publication/phoenix-resilient-llm-training-with-hot-swapping-via-zero-overhead-checkpoint/

# `featured.png` is the image on the home page card.
# `preview_only` hides it from the page header, because the page body shows it with a caption.
image:
  focal_point: Smart
  preview_only: true
---

PHOENIX keeps LLM training going through permanent node failures. It swaps in spare nodes without terminating the job.

{{< figure src="featured.png" caption="Conceptual landscape of fault-tolerance strategies. Existing approaches trade error-free overhead against recovery overhead, and PHOENIX aims to keep both low." >}}

- In-memory checkpointing runs off the critical path and overlaps with computation, so it adds no overhead during error-free execution.
- A communicator reconstruction protocol replaces failed nodes with spares at runtime. Memory state is rebuilt from the in-memory checkpoints with minimal recomputation.
- In tests with up to 512 A100 GPUs and models of up to 65B parameters, recovery completes in under 40 seconds.
