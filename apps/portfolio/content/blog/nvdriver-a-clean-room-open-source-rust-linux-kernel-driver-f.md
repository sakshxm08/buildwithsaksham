---
title: "Nvdriver: A Clean‑Room, Open‑Source Rust Linux Kernel Driver for Nvidia GPUs"
description: "Nvdriver just hit GitHub with a clean‑room, open‑source Rust kernel driver that aims to replace NVIDIA’s proprietary Linux module. Built with !nostd and de"
pubDate: 2026-11-30
category: "Open Source"
readTime: 12
cover: "/blog-covers/nvdriver-a-clean-room-open-source-rust-linux-kernel-driver-f.png"
blocks: {"tldr":["Nvdriver is a clean‑room, open‑source Rust kernel driver that drops in as a replacement for NVIDIA's proprietary Linux module.","Built with #![no_std], it maintains binary compatibility, letting CUDA, PyTorch, cuDNN, nvidia‑smi and other tools run unchanged.","It removes NVIDIA's artificial software locks, unlocking PCIe BAR1 P2P, Resizable BAR, GPUDirect RDMA and unrestricted NVENC.","Early Tesla V100 tests show a 26 % memory‑bandwidth boost by raising the HBM2 clock to 1 107 MHz."],"stats":[{"value":"26%","label":"Memory‑bandwidth increase on Tesla V100"},{"value":"1,107 MH","label":"Unlocked HBM2 memory clock (vs 877.5 MHz capped)"},{"value":"557","label":"GitHub stars for the nvdriver repository"},{"value":"41","label":"Commits on the master branch"}],"chart":{"title":"HBM2 memory clock settings","unit":"MHz","note":"Factory‑capped vs. unlocked clock on Tesla V100","items":[{"label":"Capped","value":877.5},{"label":"Unlocked","value":1107}]},"flow":{"kind":"steps","title":"How nvdriver works","steps":[{"label":"Compile","text":"The driver is written in Rust with #![no_std] and compiled to a kernel object (nvidia_rs.ko)."},{"label":"Match ABI","text":"It reproduces exact CONFIG_MODVERSIONS symbols so the existing NVIDIA userspace stack loads unchange"},{"label":"Unlock features","text":"At load time it writes new hardware registers (e.g., v100_hbm_ndiv=82) to raise memory clocks and en"},{"label":"Run workloads","text":"Applications like CUDA, PyTorch, cuDNN, nvidia‑smi and NVENC operate with full hardware capabilities"}]}}
slides: ["/blog-covers/nvdriver-a-clean-room-open-source-rust-linux-kernel-driver-f-slide-1.png","/blog-covers/nvdriver-a-clean-room-open-source-rust-linux-kernel-driver-f-slide-2.png"]
---

Nvdriver just hit GitHub with a clean‑room, open‑source Rust kernel driver that aims to replace NVIDIA’s proprietary Linux module. Built with `#![no_std]` and designed as a drop‑in for the existing userspace stack (CUDA, cuDNN, PyTorch, nvidia‑smi, NVENC/DEC, etc.), it promises out‑of‑the‑box support for everything from legacy Maxwell and Pascal GPUs to the latest GSP‑RM architectures, while removing the artificial software locks NVIDIA ships in its closed driver. Early benchmarks on a Tesla V100 show a 26 % boost in memory bandwidth by unlocking the HBM2 clock limit, and the driver also enables PCIe BAR1 P2P, Resizable BAR, GPUDirect RDMA and unrestricted NVENC sessions without any vendor‑imposed allowlists.

In this post we’ll walk through how nvdriver achieves binary compatibility with the stock NVIDIA kernel modules, explore the clean‑room development process that keeps it free of proprietary code, and dive into the practical implications for developers—whether you’re tuning deep‑learning workloads, building custom GPU‑accelerated services, or just want full control over your hardware. We’ll also look at the current limitations, how to build and load the driver on a typical Linux distribution, and what the roadmap might hold as the Rust ecosystem (including the newly stabilised allocator API) continues to mature.

## What happened

Nvdriver hit the public repository nvdriver on GitHub as a clean‑room, open‑source Rust driver for Nvidia GPUs that runs inside the Linux kernel.  The project is written entirely with `#![no_std]`, meaning it does not depend on the standard library and can be compiled directly into a kernel module.  Its primary goal is to act as a drop‑in replacement for Nvidia’s proprietary kernel driver, exposing the same entry points and module versioning so that the existing kernel infrastructure can load it without any changes to the rest of the system.  

Because the driver mirrors the binary interface of the closed‑source stack, it works out of the box with unmodified Nvidia userspace libraries.  You can run CUDA applications, PyTorch workloads, cuDNN and NCCL communication, as well as higher‑level tools like llama.cpp and the `nvidia‑smi` utility without any special patches.  The driver also supports the stock companion modules (`nvidia‑uvm.ko`, `nvidia‑modeset.ko`, `nvidia‑drm.ko`), allowing the full suite of Nvidia features to be accessed through the same kernel modules you would use with the proprietary driver.  

Beyond basic compatibility, nvdriver removes the artificial software locks that Nvidia builds into its closed driver.  Features such as PCIe and BAR1 peer‑to‑peer, Resizable BAR1, GPUDirect RDMA, and unrestricted NVENC/NVDEC sessions are available without the licensing or allow‑list checks that normally gate them.  This means that workloads ranging from deep‑learning training on PyTorch to video encoding with NVENC can run on the same hardware without the typical vendor‑imposed restrictions.  

In short, the release provides a fully functional Rust kernel driver that can be dropped into any Linux system using Nvidia GPUs, offering the same userspace experience as the proprietary stack while giving developers full control over the hardware and eliminating the vendor‑specific lock‑outs that have long limited flexibility.

## Why it matters

It matters because the driver strips away the artificial software locks that Nvidia embeds in its proprietary stack. Those locks prevent PCIe & BAR1 peer‑to‑peer, keep Resizable BAR1 disabled, block GPUDirect RDMA, and limit the number of concurrent NVENC sessions. By removing them, nvdriver opens the door to high‑speed direct memory transfers between GPUs and to the full bandwidth of the encoder, which is essential for workloads that stitch together multiple accelerators or need unrestricted video‑encode pipelines.

For developers, the impact is immediate control over the silicon they actually own. The driver works not only on the latest GSP‑RM GPUs (Turing, Blackwell, Rubin) but also on pre‑GSP architectures such as Maxwell, Pascal and Volta. That means a single, drop‑in kernel module can be used across a heterogeneous fleet without having to fall back to older, feature‑starved drivers or maintain separate code paths for each generation.

Because the artificial product‑tier and chipset gates are gone, use‑cases that Nvidia deliberately blocks become feasible. Mining‑grade CMP cards, which are shipped with compute cores disabled, can now run the full instruction set, and Ada Lovelace GPUs can have their tensor‑core speed‑select feature unlocked. In practice this translates to more compute per dollar for scientific simulations, AI training, or rendering pipelines that previously had to accept throttled performance.

In short, nvdriver restores the principle that hardware owners should be able to use every capability of their devices. By exposing PCIe & BAR1 P2P, Resizable BAR1, GPUDirect RDMA and unrestricted NVENC, it enables developers to build tighter, faster, and more flexible GPU‑centric systems without waiting for Nvidia to lift its own internal restrictions.

## How it works (background)

Nvdriver is built as a `#![no_std]` Rust module that compiles directly into a Linux kernel object (`nvidia_rs.ko`). By opting out of the standard library, the driver relies only on the kernel’s own primitives—allocators, synchronization primitives, and I/O helpers—so it can be linked with the kernel’s build system without pulling in user‑space dependencies. The Cargo configuration pins the target to `x86_64-unknown-linux-gnu` with the `kernel` feature flag, and a custom `utils.mk` Makefile drives `rustc` through `cargo` to emit a raw ELF that the kernel loader accepts as a loadable module.

To stay compatible with the existing NVIDIA userspace stack, nvdriver reproduces the exact `CONFIG_MODVERSIONS` symbols that the proprietary driver exports. Those symbols form the ABI bridge that `libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, and the companion modules (`nvidia-uvm.ko`, `nvidia-modeset.ko`, `nvidia-drm.ko`) expect. By matching the version hashes verbatim, the driver can be dropped in without any changes to the userspace libraries, letting applications such as CUDA, PyTorch, cuDNN, NCCL, and llama.cpp continue to load and run unchanged.

The implementation itself is the product of a clean‑room reverse‑engineering effort. The team leveraged publicly available research from the arikamidotnet project and the FBR‑ROM/FBR‑RAM‑Downloader utilities to understand how the hardware exposes telemetry registers and control paths that the closed driver keeps hidden. Those insights let nvdriver expose live sensor data through the standard `/sys/class/hwmon` interface and unlock performance limits that are otherwise capped by NVIDIA’s software locks. For example, on Tesla V100 GPUs the driver can raise HBM2 memory clocks to the factory‑specified 1107 MHz and enable dynamic P0 boost, all without requiring a module reload.

Because the driver never copies proprietary code and only re‑implements the documented kernel‑level interactions, it remains a fully open‑source, drop‑in replacement. The combination of `no_std` compilation, exact `CONFIG_MODVERSIONS` bridging, and clean‑room hardware research gives us a Rust driver that talks to the kernel and the GPU in the same way the official binary does, while exposing the hardware’s full capabilities to the Linux ecosystem.

## Key details and numbers

On a Tesla V100 (GV100) the driver lifts the HBM2 memory clock from the factory‑capped 877.5 MHz up to 1 107 MHz. That 26.2 % bump translates into roughly 1 041.7 GB/s of bandwidth per GPU, so a full rack of eight V100s can push about 8.33 TB/s of memory traffic. The increase is achieved without any firmware flashing; nvdriver writes the appropriate `v100_hbm_ndiv=82` value at load time and restores the original setting on unload, keeping the operation safe and reversible.

Beyond the memory boost, nvdriver implements a dynamic P0 boost that lets the GPU run at higher core frequencies when power and thermal headroom permit. The default “stable” bin is set to 1 290 MHz across all bins, while users can opt into a “golden‑bin” over‑clock of 1 425 MHz for workloads that can tolerate the extra heat. An intermediate XBAR clock of 1 380 MHz is also exposed, and the driver enforces a 1 Hz on‑die thermal guard to prevent runaway temperatures.

The project’s community traction is modest but growing. At the time of writing the repository shows 557 stars and 47 forks on GitHub, indicating a solid base of interested developers. The master branch contains 41 commits, reflecting ongoing development and bug‑fix cycles. These metrics suggest that while nvdriver is still early in its lifecycle, it has attracted enough attention to sustain incremental improvements and broader testing.

All of these figures come directly from the nvdriver GitHub page, which lists the star, fork and commit counts, and from the README that details the memory‑clock lift, bandwidth gain, and dynamic boost frequencies for the V100. Together they give a concrete picture of the performance uplift and the current level of community engagement.

## What it means for developers

Running your existing CUDA‑based stacks—whether it’s PyTorch, cuDNN, NCCL, or even the `nvidia‑smi` tooling—doesn’t require any source changes when you switch to nvdriver. The driver implements the exact `CONFIG_MODVERSIONS` bridges that the proprietary stack expects, so the same `libcuda.so` and `libnvidia‑ml.so` libraries load unchanged. In practice this means you can drop the driver into a CI pipeline or a research notebook and keep the same code paths, while instantly gaining access to features that the closed driver deliberately hides, such as PCIe & BAR1 peer‑to‑peer, Resizable BAR1, and unrestricted NVENC sessions.

Beyond functional compatibility, nvdriver surfaces live hardware telemetry through the standard Linux `hwmon` interface. Sensors like `temp1_input`, `power1_average`, `gpc_clock_mhz`, and `mem_util_pct` appear under `/sys/class/hwmon`, making them consumable by familiar monitoring tools such as **lm‑sensors**, **btop**, and **nvtop**. This native exposure eliminates the need for the proprietary `nvidia‑smi` binary to pull metrics, and it lets you script alerts or integrate GPU health data into existing observability stacks without additional glue code.

Because the driver is a clean‑room, open‑source replacement, it sidesteps NVIDIA’s licensing checks and product‑tier restrictions. There is no vGPU or CSP allowlist to negotiate, and the driver can be loaded on any supported GPU—from legacy Maxwell and Pascal chips up to modern GSP‑RM architectures—without a vendor‑issued key. That drop‑in nature simplifies deployment across heterogeneous environments: HPC clusters can provision nodes without worrying about driver licensing, AI research labs can spin up containers that just mount the kernel module, and edge devices can run the driver without a persistent internet connection for license validation.

All of these properties converge on a smoother developer experience. You keep your existing CUDA code, you get richer, standards‑based telemetry, and you avoid the administrative overhead of proprietary driver distribution. For teams that need reproducible, auditable stacks—whether on a multi‑node supercomputer or a single‑board AI accelerator—nvdriver offers a pragmatic path forward without sacrificing performance or feature set.

## Limits and caveats

Nvdriver already supports a fairly broad set of Nvidia GPUs, from pre‑GSP architectures (Maxwell, Pascal, Volta) up through modern Turing‑Blackwell‑Rubin GSP‑RM devices. Because the driver is built from a clean‑room reverse‑engineering effort, the implementation for each new architecture has to be derived from publicly observable behavior rather than from Nvidia’s own documentation. In practice this means that when Nvidia releases a brand‑new GPU generation, the open‑source driver may trail the proprietary stack by several months while the community gathers enough hardware traces to add reliable support【source 1】.  

The driver deliberately avoids shipping any of Nvidia’s closed‑source firmware blobs. While this keeps the codebase fully auditable, it also means that features which depend on microcode that Nvidia only distributes in binary form are not available. Examples include certain power‑management tricks, secure boot pathways, and some of the more exotic video‑encode/decode accelerators that rely on proprietary ROM. Users can still run the standard CUDA, cuDNN and other userspace libraries, but they should not expect the full feature parity of the official driver for those advanced capabilities【source 1】.  

Running a kernel driver written in Rust adds another practical hurdle: the Linux kernel must be compiled with Rust support enabled. At the time of writing, Rust is only available as an optional component in the mainline kernel and is not turned on by default in many mainstream distributions. Consequently, you either need to use a distro that ships a Rust‑enabled kernel, build your own kernel with `CONFIG_RUST=y`, or rely on a custom DKMS package that can pull in the necessary toolchain. This extra step can be a blocker for users who prefer out‑of‑the‑box installations【source 1】.  

Finally, because Nvdriver does not include Nvidia’s proprietary firmware, any future hardware revisions that introduce new microcode requirements will need a corresponding open‑source firmware release before the driver can fully exploit them. Until such firmware is produced, those GPUs will work with basic functionality but may miss performance optimisations or stability fixes that are baked into Nvidia’s closed blobs.

## Key takeaways

- nvdriver is a clean‑room, open‑source Rust Linux kernel driver for NVIDIA GPUs that runs as a drop‑in replacement for NVIDIA’s proprietary kernel driver.  
- It works out of the box with unmodified NVIDIA userspace libraries and tools such as CUDA, PyTorch, cuDNN, NCCL, nvidia‑smi, NVENC/NVDEC, and the stock companion modules (nvidia‑uvm.ko, nvidia‑modeset.ko, nvidia‑drm.ko).  
- The driver removes NVIDIA’s artificial software locks, enabling features like PCIe & BAR1 peer‑to‑peer, Resizable BAR1 by default, GPUDirect RDMA, unrestricted NVENC sessions, and native support for pre‑GSP architectures (Maxwell, Pascal, Volta) as well as modern Turing‑Blackwell‑Rubin GPUs.  
- On Tesla V100 (GV100) cards, nvdriver can raise HBM2 memory clocks from the stock 877.5 MHz to 1107 MHz, delivering a 26.2 % increase in memory bandwidth (≈1,041.7 GB/s per card).  
- It provides live hardware telemetry via standard Linux hwmon interfaces, exposing sensors such as temperature, power, clock speeds, and utilization for tools like lm‑sensors, btop, and nvtop.

## Sources

- [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver)
- [The state of Rust allocators in 2026: stabilised](https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/)
- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate)
