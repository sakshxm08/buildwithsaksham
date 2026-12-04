---
title: "MiniMax-M4: Exploring the Open-Weight Multimodal Mixture-of-Experts Model for Developers"
description: "MiniMax‑M4 just hit the open‑weight scene, and it’s doing something most large language models still shy away from: native multimodality combined with a Mi"
pubDate: 2026-12-04
category: "AI & LLMs"
readTime: 12
cover: "/blog-covers/minimax-m4-exploring-the-open-weight-multimodal-mixture-of-e.png"
blocks: {"tldr":["MiniMax‑M4 is a 2.74 T‑parameter open‑weight MoE model with only 66 B active per token.","It supports a 1 million‑token context window using MSA2 and MFlashKV KV‑offloading.","The design yields higher throughput on Ascend 950DT than many smaller open models.","Weights are not yet public but the code and evaluation results are released."],"stats":[{"value":"2.74T","label":"total parameters in the backbone"},{"value":"66B","label":"active parameters per token via MoE routing"},{"value":"1M","label":"token context window size"},{"value":"950DT","label":"accelerator showing higher throughput"}],"chart":null,"flow":{"kind":"steps","title":"MiniMax‑M4 inference pipeline","steps":[{"label":"MoE routing","text":"Each token activates only 66 B of the 2.74 T parameter pool."},{"label":"MSA2 attention","text":"Sparse attention reshapes the matrix to limit KV growth."},{"label":"MFlashKV offload","text":"KV cache streams to SSDs via PCIe with negligible latency."},{"label":"Long‑context inference","text":"Supports up to 1 M tokens in a single forward pass."},{"label":"Hardware acceleration","text":"Runs efficiently on Ascend 950DT, delivering higher throughput than smaller models."}]}}
slides: ["/blog-covers/minimax-m4-exploring-the-open-weight-multimodal-mixture-of-e-slide-1.png","/blog-covers/minimax-m4-exploring-the-open-weight-multimodal-mixture-of-e-slide-2.png"]
---

MiniMax‑M4 just hit the open‑weight scene, and it’s doing something most large language models still shy away from: native multimodality combined with a Mixture‑of‑Experts (MoE) architecture that scales to a 2.74 trillion‑parameter backbone while only activating 66 billion parameters per token. The model also pushes the context window out to a million tokens and introduces MiniMax Sparse Attention 2 (MSA2) plus MFlashKV, which offload the KV cache to SSDs without adding noticeable latency. In practice, the design lets you run the model on a broader range of accelerators—MiniMax even reports higher throughput on Ascend 950DT than many smaller open‑weight models on GB300—making it a compelling candidate for developers who need long‑horizon reasoning, code generation, or agentic tasks.

In this post we’ll walk through the core technical choices behind MiniMax‑M4, explore how its hardware‑aware design (the MoE routing, MSA2, and KV offloading) translates into real‑world efficiency, and compare its performance on coding and long‑context benchmarks to other open models. We’ll also show how to spin up the model with existing serving stacks (e.g., vLLM or SGLang) and discuss practical considerations such as memory budgeting and latency tuning, so you can start experimenting with this new frontier of open‑weight multimodal AI.

## What happened

MiniMax‑M4 arrived as an open‑weight model that natively handles multiple modalities through a Mixture‑of‑Experts (MoE) architecture. The technical report describes the system as having **2.74 trillion total parameters**, but thanks to the MoE routing only **66 billion parameters are active for each token** that passes through the network. This design lets the model keep the expressive power of a multi‑trillion‑parameter system while staying within the compute budget of a much smaller dense model.

A standout feature of MiniMax‑M4 is its **1 million‑token context window**. Most publicly available large language models cap context lengths at 4 K–32 K tokens, so extending the window by two orders of magnitude opens new possibilities for long‑form reasoning, code generation, and multimodal tasks that require extensive reference material. The authors achieve this scale by pairing the MoE backbone with hardware‑aware components such as MiniMax Sparse Attention 2 (MSA2) and MFlashKV, which offload key‑value caches to SSDs without adding noticeable latency.

The release package includes the model’s code, training details, and evaluation results, but the **weights themselves are not yet public**. The repository notes that “we will release the weights soon,” signalling an intention to make the full model accessible to the research community in the near future. Until then, developers can explore the architecture, read the technical report, and experiment with the supporting tools that the team has open‑sourced.

By combining a massive parameter pool, token‑level sparsity, and an unprecedented context length, MiniMax‑M4 pushes the frontier of open‑weight, multimodal MoE models. The upcoming weight release will let developers test the model on real workloads, compare its efficiency against smaller dense baselines, and explore how the long‑context capabilities translate into practical gains for coding, agentic, and other long‑horizon tasks.

## Why it matters

The 1 M‑token context window in MiniMax‑M4 opens up a practical space for long‑range reasoning that was previously out of reach for most open models. With that amount of context you can feed an entire codebase, a multi‑page design document, or a sequence of planning steps into a single forward pass, letting the model keep all relevant symbols and dependencies in view. That makes it feasible to generate or refactor code across dozens of files, or to orchestrate multi‑step tool use without repeatedly truncating the prompt.

MiniMax‑M4’s Mixture‑of‑Experts design keeps the per‑token compute low—only 66 B parameters are active for any token—while still drawing from a 2.74 T parameter pool. The sparse routing means each token only touches a small slice of the model, which translates into higher scaling efficiency: you get the expressive power of a trillion‑parameter model without the proportional increase in FLOPs or memory bandwidth. In practice this lets developers run the model on a broader class of accelerators while preserving the quality gains that come from massive parameter counts.

The technical report shows that MiniMax‑M4 reaches competitive scores on long‑horizon coding benchmarks and agentic tasks, narrowing the performance gap with closed‑source offerings that have traditionally dominated these domains. By publishing the weights and the training pipeline, the project gives the community a concrete reference point for how open‑weight models can handle the same kinds of complex, sequential problems that were once the exclusive province of proprietary systems.

Finally, the hardware‑aware design choices—such as MiniMax Sparse Attention 2 and the MFlashKV offloading mechanism—push inference efficiency toward the “power wall” of current accelerators. By moving KV caches to SSDs without incurring noticeable latency, the model sidesteps HBM capacity limits and achieves higher throughput on devices like the Ascend 950DT. This approach aligns with emerging sparse‑KV solutions (e.g., BasinKV) that aim to keep GPU memory usage bounded while still supporting very long contexts, making large‑scale, multimodal inference more accessible for everyday development workflows.

## How it works (background)

MiniMax‑M4 follows the classic Mixture‑of‑Experts (MoE) pattern where each token is dispatched to only a handful of expert feed‑forward layers. In practice the routing network selects a small subset of the 2.74 T total parameters, so that roughly 66 B parameters are active for any given token. This sparsity lets the model keep a massive capacity while the per‑step compute and memory footprints stay comparable to dense models of much smaller size.

Two system‑level innovations make the huge context window practical. MiniMax Sparse Attention 2 (MSA2) reshapes the attention matrix so that the key‑value (KV) cache can be streamed out of high‑bandwidth memory (HBM) without stalling the compute pipeline. MFlashKV then offloads the KV cache to SSDs, using a flash‑aware paging scheme that prefetches the needed blocks over PCIe while earlier transformer layers are still executing. The authors report that this offloading “does not add latency,” allowing a 1 M‑token context to be served on accelerators that would otherwise run out of VRAM.

Training adopts a scale‑out‑then‑scale‑in workflow. Multiple clusters train specialized experts in parallel, each cluster focusing on a different domain or modality. Once the experts have converged, a multi‑teacher on‑policy distillation (MOPD) step merges their knowledge into a single unified model. This distillation preserves the diverse capabilities of the specialist experts while collapsing the architecture back to a single inference graph.

All of these choices are tied together by a deep model‑system co‑design that targets the memory and compute characteristics of modern AI chips such as the Ascend 950DT. By aligning layer shapes, attention patterns, and KV‑cache handling with the accelerator’s HBM limits and PCIe bandwidth, MiniMax‑M4 achieves higher throughput and lower latency than many smaller open‑weight models running on older hardware. The result is a multimodal MoE that scales both in parameter count and in usable context length without sacrificing efficiency.

## Key details and numbers

MiniMax‑M4 packs a massive 2.74 trillion parameters, but thanks to its Mixture‑of‑Experts routing only 66 billion of those are active for any given token. This sparsity lets the model keep the compute cost comparable to a dense 66 B model while still benefiting from the capacity of a trillion‑scale network. The architecture also supports a 1 million‑token context window, made practical by the KV‑offloading pipeline that streams the key‑value cache to fast storage instead of keeping it all in HBM.

The on‑device memory pressure is further eased by two system‑aware innovations. MiniMax Sparse Attention 2 (MSA2) trims the attention matrix so that each layer only attends to a subset of tokens, and MFlashKV offloads the growing KV cache directly to SSDs with minimal latency impact. Together they let the model run on accelerators that have limited high‑bandwidth memory, such as a single Ascend 950DT, without running out of VRAM.

Performance measurements on the Ascend 950DT show MiniMax‑M4 delivering higher throughput and lower latency than a range of smaller open‑weight models that are typically run on GB300‑class GPUs. In practice this means developers can get faster inference for long‑context tasks—like code generation over hundreds of thousands of tokens—without needing a multi‑GPU cluster.

Community interest is evident from the public repository: the project has accumulated 544 stars and 21 forks on GitHub. While the codebase is still early‑stage, the star count suggests a solid base of developers watching the project, and the forks indicate that people are already experimenting with adaptations or integrations. This level of engagement provides a useful signal that MiniMax‑M4 is attracting attention beyond the original authors.

## What it means for developers

Developers can now prototype truly multimodal pipelines—vision‑language captioning, code‑language generation, or even image‑guided debugging—without routing requests through closed‑source APIs. Because MiniMax‑M4’s weights are public, you can pull the model into a local environment, feed it image tensors alongside text prompts, and keep the entire data flow under your control. This opens the door to research‑grade experiments where privacy, latency, or custom tokenization matter more than convenience.

The 1 M‑token context window is another game‑changer. With a window that far exceeds the typical 4K–32K limits of most open models, you can feed whole design documents, long codebases, or multi‑page PDFs in a single forward pass. That makes document‑level analysis, long‑form code assistance, and multi‑turn planning feasible without stitching together overlapping windows or external memory modules. The technical report notes the use of MiniMax Sparse Attention 2 (MSA2) and MFlashKV to keep KV‑cache latency low even at this scale (Source 1).

Inference remains cost‑effective because only 66 B parameters are active for each token, thanks to the Mixture‑of‑Experts routing. On hardware that supports sparse kernels—such as the Ascend 950DT accelerator where MiniMax‑M4 already shows higher throughput than many smaller open models (Source 1)—you can achieve lower per‑token compute and memory footprints than dense equivalents. This efficiency translates into cheaper cloud bills or the ability to run the model on mid‑range GPUs that expose the necessary sparse‑attention primitives.

Finally, the open‑weight release means you can fine‑tune the model on domain‑specific data, distill it into a smaller student, or embed it in custom serving stacks using familiar libraries. The repository signals compatibility with Hugging Face Transformers and vLLM once the checkpoints are published, mirroring the integration path taken by other recent open releases (Source 2, Source 3). In practice, you’ll be able to load MiniMax‑M4 with a single `from transformers import AutoModel` call, plug it into an existing vLLM server, and start experimenting with the full multimodal, long‑context capabilities right away.

## Limits and caveats

The inference pipeline for MiniMax‑M4 leans heavily on the custom sparse‑attention kernel (MSA2) and the MFlashKV off‑loading mechanism described in the repository. Those kernels are currently shipped only as part of the MiniMax‑M4 codebase and are not yet integrated into the mainstream runtimes that most developers use today (e.g., the default vLLM or SGLang builds). If you try to run the model with a vanilla runtime, you’ll either fall back to dense attention – which blows past the HBM budget – or you’ll need to manually stitch in the specialized kernels, a step that can be non‑trivial.

Even with the off‑loading path, the 1 M‑token context window still forces the KV cache to live on SSD‑class storage. The BasinkV implementation shows how a pinned‑host or NVMe cache can keep the GPU working set small, but it also means every cache miss incurs a PCIe transfer. On systems without fast NVMe drives or with limited PCIe bandwidth, you’ll see noticeable I/O latency that can dominate the overall response time.

The performance numbers in the technical report are measured on an Ascend 950DT accelerator, where MiniMax‑M4 “achieves higher throughput and lower latency than many smaller open‑weight models.” Those results do not automatically transfer to other hardware. NVIDIA H100, consumer‑grade RTX GPUs, or even older Ascend chips have different memory hierarchies and kernel support, so you should expect variability in both throughput and latency.

At the time of writing, the repository notes that “we will release the weights soon,” and no download link is available yet. Until the official checkpoint is published, developers can only experiment with the model architecture and the supporting code. Finally, the MoE routing logic that selects which expert processes each token can become a source of latency spikes if the token distribution leads to uneven expert load. In practice, this means you might see occasional slow‑downs when the routing matrix is poorly balanced, a behavior that is not captured by the average‑case benchmarks.

## Key takeaways

- MiniMax‑M4 is an open‑weight, natively multimodal Mixture‑of‑Experts model with **2.74 trillion total parameters** and **66 billion active parameters per token**.  
- It supports a **1 million‑token context window**, far exceeding typical LLM context lengths.  
- The model introduces **MiniMax Sparse Attention 2 (MSA2)** and **MFlashKV**, which offload the KV cache to SSDs to avoid HBM capacity limits without adding latency.  
- Training and inference are optimized for a wide range of accelerators through hardware‑aware design, achieving high compute utilization and “pushing workloads to the hardware power wall.”  
- A “scale‑out‑then‑scale‑in” pipeline is used: multiple clusters train specialized experts in parallel, then their capabilities are merged into a single model via **multi‑teacher on‑policy distillation (MOPD)**.  
- Evaluations show MiniMax‑M4 delivers competitive performance on long‑horizon coding and agentic tasks while offering higher throughput and lower latency than many smaller open‑weight models on the **Ascend 950DT** accelerator.

## Sources

- [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4)
- [Prelude 9B open European model](https://openeurollm.eu/blog/prelude-announcement)
- [zellige-ai/basinkv: Bounded-VRAM sparse KV-cache serving for llama.cpp, SGLang, and vLLM V1](https://github.com/zellige-ai/basinkv)
