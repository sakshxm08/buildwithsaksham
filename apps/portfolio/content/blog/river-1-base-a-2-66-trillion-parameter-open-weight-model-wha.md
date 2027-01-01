---
title: "River-1-Base: A 2.66‑Trillion‑Parameter Open‑Weight Model – What It Means for Developers"
description: "River‑1‑Base just landed, and it’s a 2.66‑trillion‑parameter open‑weight foundation model that runs with 50× sparsity—only 52.8 B parameters are active per"
pubDate: 2027-01-01
category: "AI & LLMs"
readTime: 11
cover: "/blog-covers/river-1-base-a-2-66-trillion-parameter-open-weight-model-wha.png"
blocks: {"tldr":["River‑1‑Base is a 2.66 T‑parameter MoE model with 50× sparsity (52.8 B active per token).","Trained in 60 days on 2,304 NVIDIA GB300 GPUs, achieving 57 % MFU and 97.7 % good‑put.","Costs about $7.5 M for the full 1.38 M GPU‑hour run and offers a native 1 M‑token context.","All weights are publicly released on Hugging Face with a post‑training console."],"stats":[{"value":"2.66T","label":"total parameters"},{"value":"52.8B","label":"active parameters per token"},{"value":"1M","label":"native context length (tokens)"},{"value":"$7.5M","label":"estimated training cost"}],"chart":null,"flow":{"kind":"steps","title":"Training and release pipeline","steps":[{"label":"Model design","text":"Mixture‑of‑experts with 1,536 experts, 16 active per token (≈50× sparsity)."},{"label":"Hardware setup","text":"2,304 NVIDIA GB300 GPUs run a custom Rust/CUDA stack for 60 days."},{"label":"Utilization","text":"Sustained 57 % MFU and 97.7 % rolling good‑put, totaling 1.38 M GPU‑hours."},{"label":"Cost & output","text":"Training cost ≈$7.5 M; model achieves frontier code/science performance."},{"label":"Release","text":"Weights posted on Hugging Face and a console provided for post‑training work."}]}}
slides: ["/blog-covers/river-1-base-a-2-66-trillion-parameter-open-weight-model-wha-slide-1.png","/blog-covers/river-1-base-a-2-66-trillion-parameter-open-weight-model-wha-slide-2.png"]
---

River‑1‑Base just landed, and it’s a 2.66‑trillion‑parameter open‑weight foundation model that runs with 50× sparsity—only 52.8 B parameters are active per token—while offering a native 1 M‑token context. Built by a four‑person team in roughly 60 days on 2,304 NVIDIA GB300 GPUs, the model hit a sustained 57 % MFU and 97.7 % good‑put, delivering frontier‑level code and scientific reasoning at roughly half the token budget of comparable proprietary systems. The release includes downloadable weights on Hugging Face and a console for post‑training, positioning River‑1‑Base as the most efficient publicly available MoE model to date.

In this post we’ll unpack what those numbers mean for you as a developer: how the extreme sparsity and high hardware utilization translate into lower training costs (about $7.5 M for the full run), what the 1 M‑token context enables for long‑form tasks, and how you can start fine‑tuning or extending the model using the provided tools. We’ll also compare River‑1‑Base’s sample‑efficiency and compute profile against other frontier models, and discuss practical considerations for deploying a model of this scale in production environments.

## What happened

River announced the release of River‑1‑Base, an open‑weight foundation model that packs a total of 2.66 trillion parameters. Thanks to a mixture‑of‑experts architecture, only 52.8 billion of those parameters are active for any given token, which translates to roughly 50.4× sparsity. The model also ships with a native 1 million‑token context window, a scale that few publicly available models support today.

The training run was strikingly fast for a model of this size. A four‑person team at River completed the entire pre‑training in about 60 days, running on a cluster of 2,304 NVIDIA GB300 GPUs. Their custom Rust and CUDA stack sustained a 57 % matrix‑multiply‑utilization (MFU) and achieved 97.7 % rolling good‑put, more than double the MFU seen in prior open‑weight MoE runs on similar hardware. In total the effort consumed roughly 1.38 million GPU‑hours, which the team estimates cost around $7.5 million at market rates.

River‑1‑Base was trained on a corpus of 15.42 trillion tokens. By keeping the active compute per token low while scaling total parameter capacity, the model learns far more per token than dense counterparts that often require 30 + trillion tokens to reach comparable quality. This sample‑efficiency, combined with the high hardware utilization, allowed River to hit frontier‑level performance with substantially less compute than competing proprietary models.

All of the model weights are publicly available on Hugging Face, and River provides a console for post‑training collaboration. The release is positioned as a step toward giving organizations full ownership of the models they run day‑to‑day, while still competing with the latest closed‑source frontier systems.

## Why it matters

River‑1‑Base’s held‑out loss on a private evaluation set for code and scientific text is the lowest we have seen among any publicly released models that we could test. That metric matters because it directly reflects how well the model can generalize to the kinds of tasks developers care about—writing correct code snippets, parsing LaTeX, or answering technical questions—without further fine‑tuning. In practice, a lower loss translates into higher zero‑shot accuracy and fewer hallucinations when the model is used as a coding assistant or a research aid.

What makes the result striking is that River‑1‑Base reaches this quality while using far less pre‑training compute than its peers. The team reports that comparable base and post‑trained models needed two to ten times more FLOPs to hit similar performance levels. By scaling sparsity to 50× (52.8 B active parameters per token) and keeping the active compute budget modest, the model learns more per token, so it can hit frontier‑level code and scientific reasoning with roughly half the token count of a dense 33 T‑token model such as DeepSeek‑V4‑Pro‑Base.

Beyond sample efficiency, the training run showcases frontier‑level hardware efficiency. River‑1‑Base sustained 57 % model‑flop‑utilization (MFU) and a 97.7 % rolling 24‑hour good‑put across 2,304 NVIDIA GB300 GPUs. Those numbers are more than double the MFU reported for earlier open‑weight Mixture‑of‑Experts runs on similar hardware, proving that high sparsity no longer forces a dramatic drop in GPU utilization.

All that efficiency comes at a concrete cost. The full pre‑training consumed about 1.38 million GB300 GPU‑hours, which translates to roughly \$7.5 million at a market rate of \$5.45 per hour (the authors note an alternative estimate of about \$6 million at steady‑state speed). For a four‑person team to deliver a 2.66‑trillion‑parameter model in just 60 days, that price point is a clear signal that open‑weight frontier models can be built without the multi‑hundred‑million‑dollar budgets that have traditionally limited access to the very best LLMs.

## How it works (background)

River‑1‑Base relies on a mixture‑of‑experts (MoE) transformer where each layer contains 1,536 fine‑grained experts, but only 16 of them are activated for any given token. This 50× sparsity means that, instead of multiplying a full 2.66‑trillion‑parameter weight matrix, the model performs a much smaller matrix multiply on the selected experts, keeping the per‑token compute roughly constant while the total parameter count scales dramatically.  

The sparsity is what enables the Rust‑and‑CUDA training stack to stay busy. By shrinking each expert’s matrix size, the kernels fit more comfortably in GPU registers and shared memory, and the all‑to‑all dispatch that shuffles tokens to the right experts stays efficient. On 2,304 NVIDIA GB300 GPUs the system sustained a 57 % model‑flop‑utilization (MFU) and 97.7 % rolling goodput, more than double the MFU seen in earlier open‑weight MoE runs on similar hardware.  

Because the active compute per token is fixed, scaling the total number of experts directly improves sample efficiency. River‑1‑Base learns more from each of the 15.42 trillion tokens it sees, achieving frontier‑level coding and reasoning quality with roughly half the token budget of dense models that need 30 + trillion tokens. The fixed active compute also means that the model can ingest a 1 M‑token context without a proportional increase in FLOPs, letting it extract richer patterns from longer sequences.  

Routing tokens to the appropriate experts is handled by Engram conditional memory, a learned routing mechanism that quickly decides which subset of the 1,536 experts should process a token. Engram uses the token’s hidden state to compute a conditional probability distribution, then selects the top‑16 experts. This deterministic yet data‑dependent routing keeps dispatch overhead low while ensuring that each token is processed by the most relevant experts, preserving both hardware utilization and the model’s ability to specialize across the massive expert pool.

## Key details and numbers

River‑1‑Base packs a total of **2.66 trillion parameters**, but only **52.8 billion of them are active for each token**. That translates to a sparsity factor of about **50.4×**, meaning roughly **2 % of the model’s parameters** participate in any single forward pass. The active‑parameter count per token is a key driver of sample efficiency: with the same amount of compute, the model can learn far more from each token than a dense counterpart.

The pre‑training run consumed **4.88 × 10²⁴ FLOPs**. Across the 2,304 NVIDIA GB300 GPUs that powered the job, the system sustained a **57.3 % MFU** (57.7 % peak) in BF16‑equivalent precision. Good‑put was exceptionally high, with **97.7 %** of the 24‑hour median window delivering usable compute. In practice this meant the cluster ran almost continuously at peak efficiency, a stark contrast to earlier open‑weight MoE experiments that often fell below 40 % MFU.

Hardware utilization was further boosted by the model’s expert layout: each transformer layer routes through **1,536 fine‑grained experts**, with only 16 active per token. This design keeps the per‑expert matrix multiply small enough to avoid the all‑to‑all traffic penalties that typically drag GPU utilization down at higher sparsities. The result is a training pipeline that delivered frontier‑level performance while keeping the total GPU‑hour budget around **1.38 million GB300 hours**.

Finally, River‑1‑Base supports a **native context window of 1 million tokens**. This ultra‑long context is built into the architecture rather than being achieved through external window‑sliding tricks, allowing developers to feed very large documents or codebases without breaking the sequence. The combination of massive total capacity, extreme sparsity, high MFU, and long context makes the model a practical foundation for applications that need both scale and efficiency.

## What it means for developers

River‑1‑Base’s weights are already hosted on Hugging Face, so you can pull the checkpoint with a single `git lfs pull` or `transformers` call and start fine‑tuning right away. Because the model is released under an open‑weight license, there are no usage fees or API quotas to worry about—your team can run inference on‑premises, embed the model in a private service, or experiment with LoRA adapters without negotiating a commercial contract. This lowers the barrier for small startups or research groups that need full control over the model lifecycle.

The native 1 M‑token context window is a practical game‑changer for tasks that involve very long sequences. Code‑base analysis tools can now ingest an entire repository in one pass, and document‑summarization pipelines can handle multi‑megabyte reports without chunking. In practice, you’ll see fewer “context‑loss” artifacts when the model can keep the whole source material in memory, which translates to more coherent reasoning over large code graphs or legal contracts.

River’s 50× sparsity and the 57 % MFU training efficiency also signal a shift in how affordable frontier‑scale models can become. The team trained 2.66 T parameters in roughly 1.38 M GB300 GPU‑hours (about $7.5 M at market rates), a fraction of the compute budget reported for comparable dense models. If future open‑weight releases adopt similar sparsity patterns, the cost of pretraining and subsequent iteration cycles will drop, making it feasible for more organizations to experiment with trillion‑parameter models in‑house.

Finally, the open‑weight philosophy encourages you to treat the model as a piece of infrastructure you own, not a black‑box service you depend on. You can patch security fixes, add domain‑specific adapters, or even contribute back improvements through the River console. This reduces reliance on proprietary APIs, gives you predictable latency and cost, and aligns the model’s evolution with your product roadmap rather than an external provider’s release schedule.

## Limits and caveats

Even though River‑1‑Base hits an impressive 57 % MFU, the hardware bill behind that number is still massive. The team ran the full pre‑training on **2,304 NVIDIA GB300 GPUs** for roughly 1.38 M GPU‑hours, which translates to an all‑in cost of about **$7.5 M** at a $5.45 / hour market rate. That scale is well beyond what a typical research lab or startup can provision on its own, meaning reproducibility is effectively limited to organizations that can afford a dedicated rack of high‑end GPUs or have access to a large cloud credit pool.

Sparsity is the main lever that makes the model efficient, but it also brings hidden costs. River‑1‑Base’s MoE architecture routes each token to 16 of the 1,536 experts per layer, and that all‑to‑all dispatch traffic adds latency and communication overhead. The River team reports a **97.7 % goodput**, but that figure assumes the current hardware configuration and their custom Rust‑CUDA stack. If you try to scale the model to more GPUs or a different interconnect, the dispatch cost can start to dominate, and the marginal gains from adding more compute may flatten out.

The headline $7.5 M figure is lower than the budgets reported for some proprietary frontier models, yet it remains a substantial outlay for most enterprises. For teams that are budget‑constrained, the cost of acquiring or renting a 2,304‑GPU cluster, plus the engineering effort to replicate River’s training stack, can be a prohibitive barrier to entry.

Finally, the performance numbers River‑1‑Base touts come from **internal held‑out evaluations** on a private dataset collected in December 2026. While those results show lower loss on code and scientific text than comparable open models, they don’t guarantee the same behavior on downstream tasks such as open‑domain QA, dialogue, or real‑world code generation. Practitioners should expect some variance when benchmarking the model on their own workloads and be prepared to fine‑tune or adapt it to close any gaps.

## Key takeaways

- River‑1‑Base is a 2.66 trillion‑parameter open‑weight foundation model that activates 52.8 billion parameters per token, achieving 50.4× sparsity.  
- The model was trained in about 60 days by a four‑person team on 2,304 NVIDIA GB300 GPUs, reaching a sustained 57 % MFU (57.3 % MFU, 97.7 % good‑put) despite the high sparsity.  
- It consumed roughly 1.38 million GB300 GPU‑hours, estimated at about $7.5 million at a $5.45 / hour market rate, making the pre‑training cost‑effective for a frontier‑scale model.  
- River‑1‑Base was trained on 15.42 trillion tokens, half the compute of DeepSeek‑V4‑Pro‑Base, and shows the lowest held‑out code and scientific loss among the open models the team evaluated.  
- The architecture uses 1,536 fine‑grained experts per transformer layer with only 16 active per token, paired with Engram conditional memory, delivering the highest sparsity of any public autoregressive foundation model.  
- The model supports a native 1 million‑token context window, enabling developers to work with much longer sequences than typical 4‑8 k token limits.

## Sources

- [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base)
- [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)
- [SkyCUA: Towards Real-Time Computer-Use Agents](https://arxiv.org/abs/2612.48821)
