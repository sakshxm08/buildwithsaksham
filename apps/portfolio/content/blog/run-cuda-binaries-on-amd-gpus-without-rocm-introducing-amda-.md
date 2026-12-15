---
title: "Run CUDA Binaries on AMD GPUs Without ROCm – Introducing AMDA (Pure Rust)"
description: "A new Rust‑only stack called AMDA lets you run unmodified CUDA binaries on AMD GPUs without pulling in the massive ROCm ecosystem. The project ships as a 1"
pubDate: 2026-12-15
category: "Tools & Automation"
readTime: 11
cover: "/blog-covers/run-cuda-binaries-on-amd-gpus-without-rocm-introducing-amda-.png"
blocks: {"tldr":["AMDA is a 10 MiB pure‑Rust runtime that runs unmodified CUDA binaries on AMD GPUs.","It replaces the 10–25 GB HIP→ROCr stack and talks directly to /dev/kfd.","Benchmarks show up to 1,007 tokens/s (≈1.28× faster) on a MI300X versus stock ROCm.","Matrix‑core performance is within 1 % of ROCm on BF16 and FP8 GEMM workloads."],"stats":[{"value":"10 MiB","label":"Runtime size"},{"value":"1,007","label":"Tokens per second on MI300X"},{"value":"1.28×","label":"Speedup over ROCm"},{"value":"834.1","label":"BF16 GEMM TFLOP/s (AMDA)"}],"chart":null,"flow":{"kind":"steps","title":"How AMDA works","steps":[{"label":"Replace stack","text":"Swap the 10–25 GB HIP→ROCr stack with a 10 MiB Rust runtime."},{"label":"JIT compile","text":"Tier‑0 JIT compiles PTX‑free AMDGPU ELF kernels in ~54‑220 µs."},{"label":"Direct driver access","text":"Runtime talks straight to /dev/kfd and creates 64‑byte HSA AQL queues."},{"label":"Run CUDA binary","text":"Unmodified CUDA binaries execute on AMD CDNA/RDNA GPUs via shims."}]}}
slides: ["/blog-covers/run-cuda-binaries-on-amd-gpus-without-rocm-introducing-amda--slide-1.png","/blog-covers/run-cuda-binaries-on-amd-gpus-without-rocm-introducing-amda--slide-2.png"]
---

A new Rust‑only stack called **AMDA** lets you run unmodified CUDA binaries on AMD GPUs without pulling in the massive ROCm ecosystem. The project ships as a 10 MiB, std‑only runtime that talks straight to /dev/kfd and supports CUDA 12/13.5, cuBLAS, NCCL and NVML shims across a wide range of CDNA and RDNA GPUs. In early benchmarks AMDA beats stock ROCm on llama.cpp, delivering up to 1,007 tokens / s on a Qwen2.5‑0.5B decode (≈1.28× faster) and matching matrix‑core performance within a percent on both BF16 and FP8 GEMM workloads.

In this post we’ll unpack how AMDA replaces the 10–25 GB HIP → ROCr stack with a pure‑Rust core, walk through its tiered JIT and AQL‑queue architecture, and reproduce the key performance numbers. We’ll also compare it to alternatives like ZLUDA, discuss hardware compatibility, and show a minimal example of loading and executing a CUDA‑compiled kernel on an AMD card. By the end you’ll know whether AMDA is a practical drop‑in for your existing CUDA workloads.

## What happened

The AMDA project just dropped a completely self‑contained Rust stack that can execute unmodified CUDA binaries on AMD hardware without any ROCm components, the nvcc compiler, or third‑party crates. The runtime is built entirely from the Rust standard library and talks straight to the Linux /dev/kfd interface, eliminating the 10–25 GB HIP → CLR → ROCr stack that normally underpins AMD GPU compute. Because it ships as a single 10.04 MiB archive, you can drop it into a container or a bare‑metal node and start running CUDA‑12 or CUDA‑13.5 kernels immediately.

AMDA’s support matrix covers both CDNA and RDNA families. It includes pre‑compiled kernels for gfx908, gfx942 (the MI300X/MI325X line), as well as newer RDNA chips such as gfx1100, gfx1151 and gfx1200. The runtime creates 64‑byte HSA AQL queues directly on the device and uses xGMI/PCIe peer‑to‑peer for data movement, so there’s no need for GPU allow‑lists or additional drivers. All of this is achieved with a pure‑Rust JIT that can compile a kernel in as little as a few hundred microseconds, orders of magnitude faster than the LLVM path used by ROCm.

The GitHub repository currently shows 44 stars, indicating early community interest. The author’s benchmark suite demonstrates that AMDA can beat stock ROCm on llama.cpp workloads. On a MI300X, the Qwen2.5‑0.5B decode benchmark reaches 1,007 tokens / s, roughly 1.28× the ROCm baseline, while the larger Qwen2.5‑7B model sees 1.12×‑1.19× speed‑ups across different batch sizes. Matrix‑core tests also show parity or slight advantages in BF16 and FP8 GEMM performance. These results suggest that, at least for the tested LLM inference kernels, the zero‑ROCm Rust stack can deliver measurable throughput gains without sacrificing correctness.

## Why it matters

Running CUDA‑compiled binaries on AMD GPUs without pulling in the full ROCm stack changes the economics of cross‑vendor development. Because AMDA presents drop‑in shims for CUDA 12/13.5, cuBLAS, cuBLASLt, NCCL and NVML, you can take an existing CUDA‑built model or library and execute it on a CDNA or RDNA‑based AMD card with essentially no code changes. That means the months‑long effort of rewriting kernels or re‑targeting to HIP disappears, and teams can protect the investment they already made in CUDA‑centric tooling and third‑party libraries.

The most visible benefit is the reduction in runtime footprint. The traditional HIP → CLR → ROCr path can occupy 10–25 GB of files, drivers and runtime components. AMDA replaces that with a single 10 MiB pure‑Rust binary that talks directly to /dev/kfd and sets up 64‑byte HSA AQL queues. A binary of that size is trivial to ship in containers, CI pipelines or edge devices, and you no longer have to manage a complex dependency graph of ROCm packages, version pinning, or GPU allow‑lists.

Performance numbers suggest the trade‑off is not just about convenience. On a MI300X, the unmodified Qwen2.5‑0.5B decode benchmark reaches 1,007 tokens / s, which is a 1.28× improvement over the same workload running under stock ROCm. Similar gains (up to 1.28×) appear on the larger Qwen2.5‑7B model, and matrix‑core throughput stays within a few percent of ROCm‑based hipBLASLt results. Those figures show that, at least for inference‑heavy LLM workloads, AMD hardware can be competitive even without the heavyweight ROCm software stack.

For us as developers, the combination of binary reuse, a dramatically smaller deployment artifact, and competitive inference speed means we can experiment with AMD GPUs in the same pipelines we already use for NVIDIA. It lowers the barrier to trying alternative hardware, reduces operational overhead, and keeps the focus on model quality rather than on wrestling with a massive, version‑sensitive stack.

## How it works (background)

AMDA’s core is a Tier 0 native‑ISA just‑in‑time compiler written entirely in Rust. When an unmodified CUDA binary reaches the runtime, the JIT parses the PTX‑free AMDGPU ELF64 kernel and emits machine code on‑the‑fly. Because the compiler works directly on the ISA rather than feeding the code through a heavyweight LLVM pipeline, cold‑start compilation finishes in roughly 54 µs at the low end and 220 µs at the high end, which is orders of magnitude faster than the traditional LLVM‑based flow used by ROCm.

Instead of relying on the multi‑gigabyte ROCm stack (HIP → CLR → ROCr), AMDA talks straight to the kernel‑mode driver exposed as **/dev/kfd**. It creates the 64‑byte HSA AQL queues that the GPU’s hardware scheduler consumes, and it drives peer‑to‑peer links (xGMI or PCIe) for direct memory movement. By bypassing the user‑space libraries and the ROCm runtime, the stack shrinks to a few megabytes and eliminates the need for GPU allowlists or large dependency trees.

The user‑facing toolchain is provided by **amda‑nvcc**, a .cu frontend that replaces NVIDIA’s nvcc. It invokes Clang 18‑22 to compile CUDA source into AMDGPU ELF binaries, producing PTX‑free objects that the runtime can ingest without any additional translation steps. Because the frontend emits the final ELF64 format directly, developers can compile CUDA code for AMD hardware without installing NVIDIA’s proprietary toolchain or the ROCm SDK.

All of these pieces—Tier 0 JIT, direct HSA AQL queue interaction, and the Clang‑based .cu frontend—combine into a self‑contained runtime that can execute unmodified CUDA kernels on a wide range of AMD GPUs (CDNA, RDNA 2/3/3.5/4) while keeping launch latency low and the overall footprint minimal.

## Key details and numbers

The MI300X runs the Qwen2.5‑0.5B decode benchmark at 1,007.3 tokens per second with AMDA, compared with 788.3 tokens per second on the stock ROCm stack. That translates to a 1.28× speedup for the same unmodified CUDA binary, while the token‑per‑second count for the larger Qwen2.5‑7B model also shows a modest gain (roughly 1.12× to 1.19× depending on the batch size). All runs were performed on the same DevCloud MI300X hardware, using the same model quantisation (Q4_0) and identical prompt settings, so the difference isolates the runtime layer.

Matrix‑core GEMM tests on the newer MI325X reveal that AMDA matches ROCm’s raw compute throughput. The BF16 4,096³ GEMM peaks at 834.1 TFLOP/s, just 1 percent above ROCm’s 828.8 TFLOP/s. For FP8 (E4M3×E5M2) the same kernel reaches 1,488.5 TFLOP/s, essentially 0.99× the ROCm figure of 1,499.1 TFLOP/s. These numbers demonstrate that the pure‑Rust runtime can drive the matrix cores without sacrificing the theoretical performance ceiling offered by the hardware.

The core runtime archive ( amda‑core‑linux‑x86_64.tar.gz ) bundles 42 ahead‑of‑time compiled HSACO objects, each LZ4‑compressed, covering six GPU SKUs (gfx942, gfx1100, gfx1103, gfx1151, gfx1200, gfx1201). The total compressed size is 4,286.7 KiB, which is roughly 4.2 MiB for the entire multi‑SKU payload. This compact footprint replaces the 10–25 GB HIP → CLR → ROCr stack that ROCm typically requires, while still providing the necessary kernels for both CDNA and RDNA generations.

Across the board, the benchmarks illustrate that AMDA delivers a measurable speed advantage on token generation, while preserving parity on low‑level matrix‑core operations, all within a dramatically smaller runtime package.

## What it means for developers

Running an unmodified CUDA inference binary on an AMD card used to mean pulling in the whole ROCm stack, recompiling, or even rewriting kernels. With AMDA you can drop the binary onto a machine that only has the AMD driver and the 10 MiB Rust runtime, and it will talk directly to /dev/kfd. For a team that wants to experiment with a new GPU generation or migrate a fleet without a lengthy ROCm rollout, that translates into weeks rather than months of onboarding. The performance numbers reported for the same hardware show cuBLASLt‑style matrix‑core throughput within 1 % of the ROCm baseline, so you’re not sacrificing speed to get the convenience.

Because the runtime is pure Rust and has no external dependencies, it can be bundled alongside your application binary or packaged into a minimal container image. CI pipelines no longer need to install a multi‑gigabyte ROCm SDK or manage version‑specific driver packages; the only requirement is the AMD driver that already ships with most Linux distributions. This reduces build‑time complexity and brings container sizes down from the tens of gigabytes typical of ROCm‑based images to a few hundred megabytes, which in turn speeds up artifact distribution and scaling on CI agents.

The near‑parity in raw compute performance also gives you a reliable benchmark surface. You can run the same CUDA‑compiled model on an NVIDIA box and on an AMD box with AMDA, compare token‑per‑second numbers, and make hardware decisions based on cost or availability rather than on whether the code will even run. The ability to switch GPUs without code changes means you can prototype on a cheap AMD workstation, then move to a larger AMD data‑center node or even back to NVIDIA if needed, all while keeping the same inference binary and CI workflow. This flexibility lowers the barrier to adopting newer AMD silicon and makes multi‑vendor deployments a practical reality for LLM inference services.

## Limits and caveats

AMDA’s current reach is limited to Linux environments that expose the /dev/kfd interface. The runtime talks directly to that kernel driver, so any system without the KFD character device – notably Windows or macOS – cannot run the stack at all. Users on those platforms will need to fall back to ROCm, a native NVIDIA GPU, or a different compatibility layer.

The hardware list in the repository’s README enumerates the CDNA and RDNA GPUs that have been validated (e.g., gfx908, gfx942, gfx1100, gfx1151, gfx1200). Those GPUs cover the flagship MI300X/MI325X and the mainstream RDNA2/3 families, but newer silicon or less common AMD models are not part of the tested matrix. If you try AMDA on an unlisted GPU you may encounter missing kernel binaries, incorrect ISA JIT generation, or outright failures, and you’ll likely have to add custom HSACO kernels and run additional validation.

Performance numbers in the benchmark suite show parity with ROCm on a handful of workloads, but the shim layer does not yet implement every CUDA 12/13.5 feature. Edge‑case APIs, newer cuBLASLt extensions, or advanced NCCL primitives that have not been shimmed may fall back to errors or require the original ROCm stack. In those scenarios you’ll still need a ROCm installation or an NVIDIA device to run the full feature set.

In practice this means AMDA is a solid drop‑in for the supported Linux/AMD configurations and the workloads covered by the benchmarks, but you should treat it as a complementary path rather than a universal replacement. If your code relies on the very latest CUDA capabilities or runs on unsupported hardware, plan for a fallback strategy.

## Key takeaways

- AMDA is a pure‑Rust GPU runtime that lets you run unmodified CUDA binaries on AMD GPUs without requiring ROCm, nvcc, or any external crates.  
- The runtime talks directly to Linux /dev/kfd and supports AMD CDNA (gfx908/90a/942) and RDNA2/3/3.5/4 GPUs, covering models such as MI300X, MI325X, and the Strix Halo series.  
- Benchmarks show AMDA beating stock ROCm on llama.cpp: up to 1,007.3 tokens / s (1.28× faster) for Qwen2.5‑0.5B decode and 1.12–1.28× speed‑ups for Qwen2.5‑7B workloads, with zero dmesg faults across five stress runs.  
- Matrix‑core performance is on par with ROCm, achieving 834.1 TFLOP/s BF16 (1.01× ROCm) and 1,488.5 TFLOP/s FP8 (0.99× ROCm) on the MI325X, and similar parity on MI300X for large GEMM kernels.  
- AMDA’s Tier 0 native ISA JIT compiles kernels in roughly 54–220 µs cold start, which is 100–468× faster than LLVM‑based compilation paths.  
- The project ships as a 10.04 MiB, std‑only crate (amda‑core‑linux‑x86_64.tar.gz) that includes pre‑compiled AOT HSACO kernels for 42 GPU SKUs, enabling drop‑in CUDA 12/13.5, cuBLAS, cuBLASLt, NCCL, and NVML shims.

## Sources

- [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda)
- [Generated-Computers/GCPU: The operating system for AI agents, running entirely inside the GPU.](https://github.com/Generated-Computers/GCPU)
- [Go Contributions in the LLM Era](https://go.dev/blog/llm-era)
