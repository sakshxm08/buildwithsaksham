---
title: "Introducing an Experimental Rust Verifier for the SHRINCS Signature Scheme"
description: "The Rust community just got a fresh experiment: a pure‑Rust verifier for the draft SHRINCS post‑quantum signature scheme. The repository yuvadm/shrincs(htt"
pubDate: 2026-12-27
category: "Security"
readTime: 11
cover: "/blog-covers/introducing-an-experimental-rust-verifier-for-the-shrincs-si.png"
blocks: {"tldr":["Pure‑Rust, no_std SHRINCS verifier released (yuvadm/shrincs).","Implements keygen, FXMSS/SLH‑DSA signing, public‑key extraction, verification.","Safe Rust only, no unsafe code, but lacks RNG, state handling, and side‑channel hardening.","Early‑stage project: 5 stars, 1 fork, 18 commits."],"stats":[{"value":"5","label":"Stars on GitHub"},{"value":"1","label":"Forks"},{"value":"18","label":"Commits on main branch"},{"value":"48","label":"Public‑key size (bytes)"}],"chart":null,"flow":{"kind":"steps","title":"Typical usage flow","steps":[{"label":"Generate seed","text":"Fill a SEED_SIZE array with randomness (e.g., getrandom)."},{"label":"Key generation","text":"Call keygen(seed) to obtain secret and public key structs."},{"label":"Sign message","text":"Use sign(message, secret_key, optional counter/nonce) to produce a signature."},{"label":"Verify","text":"Call verify(message, signature, context, public_key) which returns true on success."}]}}
slides: ["/blog-covers/introducing-an-experimental-rust-verifier-for-the-shrincs-si-slide-1.png","/blog-covers/introducing-an-experimental-rust-verifier-for-the-shrincs-si-slide-2.png"]
---

The Rust community just got a fresh experiment: a pure‑Rust verifier for the draft SHRINCS post‑quantum signature scheme. The repository [yuvadm/shrincs](https://github.com/yuvadm/shrincs) ships a `no_std` crate that can generate keys, sign (both stateful FXMSS and stateless SLH‑DSA modes), extract public keys and verify signatures—all without unsafe code or an allocator. It’s deliberately minimal—no CSPRNG, no persistent state handling, and no side‑channel hardening—so it’s clearly marked “not for production use,” but it gives us a clean reference implementation to explore SHRINCS’s API and performance characteristics in Rust.

In this post we’ll walk through the crate’s layout, show a minimal example that signs and verifies a message, and discuss the trade‑offs of the current design (e.g., the lack of secret‑intermediate erasure and the reliance on external randomness). We’ll also point out where the implementation diverges from a production‑ready verifier and what would be needed to harden it for real‑world use.

## what happened

The yuvadm/shrincs repository was opened on GitHub to host an experimental Rust implementation of the draft SHRINCS signature scheme. The initial commit set up a no_std crate, added a Cargo.toml with the MIT license, and began populating the source tree with modules for key handling, signing and verification. Since its creation the repo has accumulated a handful of stars and a single fork, indicating modest community interest while still being early‑stage work.

The library implements the core operations needed to work with SHRINCS. It provides a keygen function that derives a secret‑key/public‑key pair from a seed, and supports both stateful FXMSS signing and stateless SLH‑DSA signing via the sign API. Public‑key extraction is exposed as pubkey_from_seckey, and verification is handled by verify, which checks a message, a serialized signature and the associated context against a public key. The README makes clear that the crate does not include a cryptographically secure RNG, persistent state management, or Bitcoin tapscript integration, and that secret intermediates are not cleared from stack memory.

The crate is published on crates.io under the name **shrincs**, making it easy to add to a Cargo project with `cargo add shrincs`. All source files are released under the MIT license, as stated in both the repository’s LICENSE file and the crate metadata. The package is marked as no_std and forbids unsafe code, reinforcing the goal of a safe‑Rust reference implementation, albeit one that is explicitly “not for production use”.

Because the implementation is deliberately minimal, it relies on external crates for randomness when examples are run (e.g., getrandom with the std feature). The repository also ships a set of example programs and fuzz tests to illustrate typical usage patterns, such as generating a key pair, signing a message with optional randomness, and verifying the resulting signature. This makes the project a practical starting point for anyone wanting to experiment with the SHRINCS design in Rust.

## why it matters

The SHRINCS scheme is one of the few post‑quantum signature constructions that has made it into the NIST draft portfolio, so having a verifier written in Rust gives us a practical foothold for experimenting with quantum‑resistant cryptography without leaving the safety guarantees of the language. Because the crate lives entirely in safe Rust and forbids any `unsafe` blocks, we can focus on the algorithmic behavior rather than worrying about low‑level memory bugs that often plague C‑style implementations. This makes it a useful teaching tool and a solid base for prototyping higher‑level protocols that need to validate SHRINCS signatures before a quantum computer becomes a realistic threat.

The library is deliberately `no_std` and requires no allocator, which means it can be dropped into bare‑metal firmware, microcontrollers, or any environment where the standard library is unavailable. In such constrained contexts, traditional cryptographic libraries either pull in heavyweight dependencies or simply cannot be used at all. By keeping the implementation allocator‑free, the crate can run in places where RAM is measured in kilobytes, opening the door for secure boot loaders or IoT devices to adopt a post‑quantum signature scheme without a full OS stack.

Beyond the practical benefits, the project demonstrates that even a sophisticated, stateful construction like SHRINCS can be expressed cleanly in safe Rust. The source tree includes key generation, both stateful FXMSS and stateless SLH‑DSA signing paths, public‑key extraction, and verification, all without a single `unsafe` annotation. This shows that the Rust type system and ownership model are expressive enough to model the intricate hash‑based tree structures and HMAC buffers required by the scheme, reinforcing the broader claim that safe Rust can handle complex cryptographic primitives without sacrificing performance or correctness.

## how it works (background)

SHRINCS is built on two complementary hash‑based constructions. The stateless branch uses SLH‑DSA, which derives a fresh one‑time key pair from a master seed for every signature, eliminating the need for persistent state. The stateful branch relies on FXMSS, a variant of the classic Merkle‑tree signature scheme that keeps a counter to ensure each leaf is used only once. By exposing both paths, the scheme lets you pick the model that matches your key‑management constraints: you can stay completely stateless or, if you have reliable storage, gain the performance benefits of a stateful signer.

The Rust crate mirrors this design with a small set of ergonomic entry points. `keygen` takes a seed and a `TreeStructure` description and returns a struct holding both the public key and the secret material. `sign` accepts a message, an optional context, the secret key, and either a `None` (to trigger the SLH‑DSA flow) or a counter for FXMSS, plus per‑signature randomness. The resulting signature object implements `as_bytes` so you can hand it directly to `verify`, which checks the indicator byte, recomputes the appropriate hash tree, and returns a boolean. Finally, `pubkey_from_seckey` extracts the public key from a secret key without re‑running the full key‑generation algorithm, useful when you only need verification later.

All of the cryptographic work lives inside the hash‑tree primitives; the crate itself does not embed any random‑number generator. In the example program the `getrandom` crate is used only to fill a seed buffer and a 16‑byte per‑signature nonce, but the library’s API never calls into `getrandom` internally. This separation means you can supply entropy from any source you trust—hardware RNGs, OS‑provided randomness, or deterministic test vectors—while keeping the core verifier free of external dependencies and suitable for `no_std` environments.

## the key details and numbers

The crate exposes a single constant, `SEED_SIZE`, that drives key generation. In the example program the code creates a mutable array `let mut seed = [0; SEED_SIZE];` and then fills it with fresh randomness via `getrandom::fill(&mut seed)`. Because the constant is defined in the library, the size of the seed is guaranteed to match the internal expectations of the draft SHRINCS algorithm, and the example shows the simplest way to obtain a correctly‑sized seed without having to hard‑code a magic number.

When verifying a signature the API requires three pieces of data: the original context byte slice, the full serialized signature (including its leading indicator byte), and the 48‑byte public key. The `verify` function is called as `verify(message, signature.as_bytes(), context, &keys.public)`, and it returns `true` only if all three inputs line up with the cryptographic checks. This design forces callers to keep the context consistent between signing and verification and makes the public‑key size explicit, which helps avoid accidental mismatches that could otherwise lead to false positives.

The repository itself is still very small. As of the latest view it has **5 stars**, **1 fork**, and **18 commits** on the `main` branch. Those numbers reflect an early‑stage experimental project rather than a mature library, and the commit history shows incremental additions such as the example binary, fuzz targets, and basic documentation. The modest activity also means that the crate is not yet intended for production use, a point the README emphasizes.

All of these details—constant‑driven seed sizing, the three‑parameter verification contract, and the current repository metrics—give a concrete picture of where the verifier stands today. They illustrate both the simplicity of the public API and the limited, experimental nature of the codebase, which is useful to keep in mind before trying it out in any serious cryptographic workflow.

## what it means for developers

Developers can pull the crate into any Rust project with a single command:

```bash
cargo add shrincs
```

After that, the API is ready to use for experimenting with post‑quantum signatures without pulling in any C bindings or external tooling. The crate ships on crates.io, so versioning and dependency resolution work exactly like any other Rust library, letting you lock to a specific revision while you prototype.

Because the implementation is written in safe Rust, forbids `unsafe`, and is compiled with `#![no_std]`, it fits comfortably into environments that lack a standard library. That means you can embed the verifier in firmware for microcontrollers, compile it to WebAssembly for browser‑side verification, or link it into bare‑metal kernels where an allocator isn’t available. The lack of `unsafe` also keeps the codebase approachable for audit and for contributors who prefer staying within the guarantees of safe Rust.

The README includes a concise, end‑to‑end example that walks you through the whole workflow. It shows how to generate a seed, call `keygen` to derive a key pair, sign a message (optionally providing extra randomness), and finally verify the signature with `verify`. The example also demonstrates using the `getrandom` crate for OS entropy, but the `shrincs` library itself remains independent of any RNG, so you can swap in a hardware RNG or a deterministic source if needed.

All of this lowers the barrier to trying out the SHRINCS scheme in real projects. You can prototype a secure communication channel, experiment with stateless versus stateful signing, or simply benchmark the signature size and verification speed against other post‑quantum candidates—all without leaving the Rust ecosystem.

## limits and caveats

The crate deliberately leaves out several pieces that a full‑stack implementation would need. It does not include a cryptographically secure random‑number generator, so you have to supply entropy yourself (for example via the `getrandom` crate). Likewise, any durable counter or state that survives a reboot must be managed outside the library, and the Bitcoin tapscript glue that the original SHRINCS draft mentions is also absent. In practice this means you’ll need to wire in your own storage layer and RNG before you can use the API in a real application.

Another practical concern is how the library treats secret material. The README notes that neither key generation nor signing erases intermediate buffers such as HMAC keys or hash state from the stack, and there is no side‑channel hardening built in. If you are working in an environment where memory scraping or timing attacks are a realistic threat, you’ll have to add your own zero‑isation and constant‑time wrappers, or run the code in a trusted execution context.

The author is explicit that the code is “Not for production use.” This disclaimer is not just a formality; the combination of missing RNG, lack of persistent state handling, and the absence of secret‑zeroing makes the crate unsuitable for any scenario where security guarantees matter. Treat it as a reference implementation or a sandbox for experimenting with the SHRINCS algorithm, not as a drop‑in component for a live service.

Finally, because the crate is `no_std` and forbids unsafe code, it is easy to embed in constrained environments, but the trade‑off is that you must bring in all the missing pieces yourself. Until those gaps are filled and the library undergoes a thorough audit, it should remain confined to test harnesses, academic demos, or fuzzing pipelines rather than production‑grade key management or transaction signing.

## Key takeaways

- The `shrincs` crate implements a no‑std, allocator‑free Rust verifier for the draft SHRINCS signature scheme, and it forbids the use of `unsafe` code.  
- It provides functions for key generation (`keygen`), signing (both stateful FXMSS and stateless SLH‑DSA via `sign`), public‑key extraction (`pubkey_from_seckey`), and signature verification (`verify`).  
- The library does **not** include a cryptographically secure random number generator, side‑channel hardening, or secret‑intermediate erasure, so developers must supply OS randomness (e.g., via the `getrandom` crate) and treat the code as non‑production‑ready.  
- For stateful signing you must reserve each counter atomically in durable, rollback‑resistant storage and never reuse it, while stateless signing can be used by passing `None` for the counter.  
- Adding the crate is as simple as `cargo add shrincs`; you can then verify signatures with a single call to `verify`, passing the original context, the full serialized signature, and the 48‑byte public key.

## Sources

- [Experimental Rust verifier for the SHRINCS signature scheme](https://github.com/yuvadm/shrincs)
- [Rust’s LLM policy doesn’t work](https://txt.ltdk.xyz/rusts-llm-policy-doesnt-work/)
- [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)
