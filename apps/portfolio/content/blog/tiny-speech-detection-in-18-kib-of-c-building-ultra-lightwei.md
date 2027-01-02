---
title: "Tiny Speech Detection in 18 KiB of C: Building Ultra‑Lightweight Audio Classifiers"
description: "Modern voice‑activity detectors have become synonymous with heavyweight neural nets that ship hundreds of kilobytes—or even megabytes—of opaque weights. Th"
pubDate: 2027-01-02
category: "Tools & Automation"
readTime: 11
cover: "/blog-covers/tiny-speech-detection-in-18-kib-of-c-building-ultra-lightwei.png"
blocks: {"tldr":["code‑vad is a 1,532‑line C99 VAD that compiles to just 17.9 KiB (≈0.8 % of Silero v5).","It achieves FA@5 % miss = 0.0777 and ROC‑AUC = 0.9764, matching or beating neural models.","All 857 Gaussian parameters occupy only 1.29 KiB thanks to INT8 quantisation.","Runs at a real‑time factor of 0.00125 (≈801× faster than real time) on 10 ms frames."],"stats":[{"value":"17.9 KiB","label":"Compiled library size"},{"value":"0.0777","label":"FA@5 % miss (code‑vad)"},{"value":"0.00125","label":"Real‑time factor"},{"value":"1.29 KiB","label":"Quantised parameter block"}],"chart":{"title":"False‑alarm rates at 5 % miss","unit":"FA","note":"Comparison of FA@5 % miss across detectors on the same split","items":[{"label":"code‑vad","value":0.0777},{"label":"TEN VAD","value":0.2508},{"label":"WebRTC mode 1","value":0.5624},{"label":"WebRTC mode 2","value":0.4991}]},"flow":{"kind":"steps","title":"How code‑vad works","steps":[{"label":"Feature extraction","text":"Compute pitch‑motion, 8‑harmonic phase‑vocoder, and noise‑floor cues per 10 ms frame."},{"label":"Dimensionality reduction","text":"Project the 13‑dimensional feature vector into an 8‑dimensional Fisher subspace."},{"label":"QDA scoring","text":"Apply a 13‑class regularised quadratic discriminant analysis using 857 quantised Gaussian parameters"},{"label":"HMM decision","text":"Feed QDA log‑likelihoods into a two‑state hidden Markov model to produce speech/non‑speech decisions"},{"label":"Streaming output","text":"Emit VAD decisions causally with no per‑frame heap allocation, achieving 0.00125× real‑time."}]}}
slides: ["/blog-covers/tiny-speech-detection-in-18-kib-of-c-building-ultra-lightwei-slide-1.png","/blog-covers/tiny-speech-detection-in-18-kib-of-c-building-ultra-lightwei-slide-2.png"]
---

Modern voice‑activity detectors have become synonymous with heavyweight neural nets that ship hundreds of kilobytes—or even megabytes—of opaque weights. The new **code‑vad** library shatters that assumption: a fully streaming VAD written in 1,532 lines of pure C99 occupies just 17.9 KiB, about 0.8 % of Silero v5’s ONNX model size, and still hits state‑of‑the‑art false‑alarm rates (FA@5 % miss = 0.0777, ROC‑AUC = 0.9764) on the standard development split. Its tiny footprint comes from a closed‑form 13‑class QDA scorer in an 8‑dimensional Fisher subspace, with all learned parameters reduced to 857 Gaussian entries that fit in 1.29 KiB of quantised data. In short, you can run a competitive VAD on a microcontroller or a low‑power edge CPU without any neural‑network runtime.

In this post we’ll unpack how code‑vad achieves that efficiency, walk through the core algorithm (Gaussian‑based QDA, pitch‑motion cues, and a two‑state HMM), and show the practical steps to integrate the 18 KiB library into your own streaming pipeline. We’ll also compare its latency (0.00125 × real‑time on 10 ms frames) and memory use against classic solutions like WebRTC VAD and TEN VAD, and discuss the trade‑offs of a pure‑code approach versus modern deep‑learning detectors. By the end you’ll have a clear picture of whether a sub‑20 KiB C VAD fits your product’s constraints and how to get it running today.

## What happened

The authors released **code‑vad**, a streaming voice‑activity detector written entirely in C99. After stripping the library down to its essentials, the compiled binary occupies just 17.9 KiB (about 18 KiB) of code. The implementation lives in a single source tree of 1,532 lines and can be dropped into any C project without pulling in external dependencies or a neural‑network runtime. Because it never allocates memory on a per‑frame basis, the detector runs with a fixed, tiny footprint that is well suited to embedded or real‑time environments.

Despite its minimalist size, code‑vad matches the accuracy of modern neural VADs. On the authors’ frozen development split it achieves a false‑alarm rate at 5 % miss (FA@5% miss) of 0.0777, which is comparable to Silero v5’s 0.0887 and substantially better than TEN VAD (0.2508) and WebRTC modes 1/2 (0.5624 / 0.4991). ROC‑AUC scores (0.9764 vs. Silero v5’s 0.9684) and other metrics such as FA@1% miss and singing false alarms also show code‑vad outperforming or matching the larger models while using far less storage.

In terms of model size, code‑vad’s compiled code is less than 1 % of the weight size of Silero v5’s ONNX model (0.79 % of the 2.22 MiB weight file and 0.05 % of its 35.4 MiB deployed footprint). The detector’s learned parameters are reduced to 857 closed‑form Gaussian values—772 matrix entries quantized to INT8 plus a handful of FP32 scalars—totaling just 1.29 KiB. This compact representation underlies a 13‑class regularized QDA scorer that operates in an 8‑dimensional Fisher subspace, combined with pitch‑motion, harmonic phase‑vocoder, and noise‑statistics cues inside a two‑state HMM.

All of this runs causally on 10 ms frames with a pure‑C real‑time factor of 0.00125 (about 801× faster than real time on a single core). No external libraries, no neural‑network inference engine, and no per‑frame heap allocation are required, making code‑vad an ultra‑lightweight, fully inspectable alternative for streaming speech detection.

## Why it matters

Modern voice‑activity detectors have become almost synonymous with deep neural networks.  In practice that means a typical VAD ships hundreds of kilobytes—or even several megabytes—of opaque weight tensors together with a heavyweight runtime such as ONNX Runtime.  Those binaries are difficult to audit, and the memory budget they consume can be prohibitive on microcontrollers, low‑power IoT boards, or browsers that must stay within a few megabytes of total payload.  

Having a VAD that lives entirely in plain C and fits in 18 KiB flips that equation.  Because every decision path is expressed as explicit arithmetic on a handful of Gaussian parameters, developers can step through the code, add breakpoints, and verify exactly how a particular acoustic cue influences the output.  That level of inspectability is essential when the detector sits in safety‑critical pipelines—think hands‑free automotive commands or medical dictation—or in privacy‑sensitive contexts where you must certify that no hidden state leaks user speech.  

The size comparison is striking: the stripped library occupies 17.9 KiB, which is only **0.79 %** of Silero v5’s 2.22 MiB ONNX weight file and **0.05 %** of its 35.4 MiB deployed footprint with the runtime.  In other words, the model is more than a hundred times smaller than the conventional neural alternative.  This reduction makes it realistic to embed VAD directly on resource‑constrained MCUs, or to compile it to WebAssembly and run it in the browser without pulling in a full inference engine.  

When a VAD can be audited, debugged, and deployed on devices that previously could not afford any speech detector at all, we gain both security and accessibility.  Developers can ship deterministic, verifiable speech‑activity logic to the edge, opening new use‑cases in embedded voice assistants, offline transcription, and any application where the cost of a megabyte‑scale neural model was the show‑stopper.

## How it works (background)

code‑vad’s core is a two‑state forward hidden‑Markov model (HMM). The “speech” and “non‑speech” states each emit a log‑likelihood that comes from a 13‑class regularized quadratic discriminant analysis (QDA) scorer. Before classification, the 13‑dimensional feature vector is projected into an 8‑dimensional Fisher subspace, which maximizes class separability while keeping the model tiny enough to fit in a few kilobytes of static data.

All of the learned parameters are closed‑form Gaussian statistics. In total there are 857 values: 772 matrix entries that are stored as INT8 quantized numbers, 51 floating‑point (FP32) scale factors that de‑quantize those entries, and 85 additional FP32 scalars or vectors that encode class means, covariances and HMM transition probabilities. The whole parameter block occupies just 1.29 KiB, which is 0.06 % of the weight size of a typical neural VAD such as Silero v5.

The acoustic front‑end supplies cues that are deliberately invariant across fast and slow time‑scales. First, a whitened pitch‑motion feature captures harmonic structure while removing spectral coloration. Second, an 8‑harmonic phase‑vocoder extracts phase‑aligned harmonic components, giving the model a stable view of voiced energy even under pitch drift. Finally, a minimum‑statistics noise estimator provides a slowly varying estimate of the background floor, allowing the HMM to distinguish true speech onsets from transient bursts of noise. By feeding these three cues into the QDA scorer, the system builds explicit invariances that a deep network would have to learn implicitly.

Because the HMM operates on 10 ms frames and the entire pipeline is pure C99 with no heap allocation, the detector runs causally with a real‑time factor of 0.00125 on a single core. The combination of a compact statistical model, quantized parameters, and carefully engineered acoustic features is what lets code‑vad achieve state‑of‑the‑art false‑alarm rates while staying under 18 KiB of compiled code.

## Key details and numbers

On the frozen development split, **code‑vad** achieves a false‑alarm rate at 5 % miss (FA@5% miss) of **0.0777**. That is markedly lower than the baselines we compared against: **TEN VAD** records **0.2508**, while the two most common WebRTC VAD modes sit at **0.5624** (mode 1) and **0.4991** (mode 2). The ROC‑AUC for code‑vad is **0.9764**, essentially on par with the neural Silero v5 detector’s **0.9684**. In the stricter FA@1% miss regime, code‑vad cuts the error by more than half, dropping from **0.5127** (Silero v5) to **0.2407**.

Beyond accuracy, the implementation runs at a real‑time factor of **0.00125** on a single CPU core, which translates to roughly **801×** faster than real time when processing 10 ms frames causally. This speed comes from a pure‑C pipeline with no heap allocation per frame, allowing the detector to keep up with streaming audio on modest hardware without any external runtime.

The model’s footprint is equally striking. All learned parameters occupy just **1.29 KiB**, which is **0.06 %** of Silero v5’s weight size. When stored in 32‑bit floating point, the same parameter set would be **61.6 %** larger, so the quantised representation saves a substantial amount of memory while still delivering competitive performance.

Together, these figures illustrate that a fully inspectable, 18 KiB C library can rival heavyweight neural VADs both in detection quality and in the ultra‑lightweight regime required for edge devices.

## What it means for developers

Embedding a voice‑activity detector that fits in 18 KiB of pure C99 changes the calculus for firmware and edge‑AI pipelines. Because the library is a single 1,532‑line source file with no external runtime, you can ship it alongside other sensor code and still stay well under the memory budgets of typical microcontrollers. The real‑time factor of 0.00125 (≈ 800× faster than real time on one core) means the detector consumes only a few hundred CPU cycles per 10 ms frame, leaving plenty of headroom for downstream processing such as keyword spotting or echo cancellation.

Since the implementation is fully open and written in standard C, it can be audited line‑by‑line, which is a stark contrast to the opaque weight files of neural VADs that often require a separate ONNX or TensorFlow runtime. You can also fork the repository and add custom cues—say, a language‑specific phoneme detector or a hardware‑accelerated pitch estimator—without worrying about compatibility layers or licensing restrictions. All learned parameters are reduced to 857 closed‑form Gaussian values, so any modification stays within a deterministic, statically allocated footprint.

The deterministic CPU usage and tiny binary size simplify deployment on platforms with strict latency budgets, such as IoT radios or real‑time communication stacks. Because there is no per‑frame heap allocation, memory usage is constant and predictable, which helps certify safety‑critical firmware. Moreover, the library’s 17.9 KiB stripped size is roughly 0.05 % of a typical ONNX‑based VAD deployment, making it feasible to bundle multiple audio processing components in the same flash image.

Overall, the code‑VAD approach lets us replace heavyweight neural models with a lightweight, auditable, and extensible C library that still delivers state‑of‑the‑art false‑alarm rates (FA@5 % miss = 0.0777) and low onset/offset lag. For developers, that translates into faster integration cycles, lower power draw, and the confidence that the VAD’s decisions can be inspected and tuned to the exact constraints of the target device.

## Limits and caveats

code‑vad’s numbers look solid on the development split that the authors kept open, but the paper explicitly notes that a sealed hold‑out evaluation has not yet been run. Because the model has only been tested on data it has already “seen” in the sense of cue selection, we can’t claim that its performance will hold up on completely new domains such as far‑field microphone arrays or languages that were absent from the training corpus. Until that sealed test is published, the generalisation claim remains an open question.

One of the more striking edge‑case failures reported in the ablations is the drop in detection when the bidirectional cues are replaced with a forward‑only version. On clean‑voice segments the detector’s hit rate falls from 15.3 % to 0 %, meaning that the system completely misses speech that would otherwise be caught. This behavior is tied to the way the two‑state forward HMM relies on future‑looking statistics; when those cues are removed the model loses its ability to distinguish quiet speech from background silence.

Even where code‑vad is competitive, its real‑world ROC‑AUC of 0.850 still trails the larger neural baselines. In multi‑talker babble the paper reports an AUC of 0.724 for code‑vad versus 0.779 for Silero v5, and the overall real‑world AUC is 0.850 compared with 0.902 for Silero v5 and 0.895 for TEN VAD. Those gaps suggest that, while the ultra‑lightweight design is attractive for constrained devices, it may not yet replace heavier models in noisy, multi‑speaker environments where robustness is critical.

## Key takeaways

- code‑vad implements a streaming voice‑activity detector entirely in 1,532 lines of C99, requiring no neural‑network libraries, external runtimes, or per‑frame heap allocation.  
- The stripped library occupies just 17.9 KiB (≈0.79 % of Silero v5’s 2.22 MiB ONNX weight file) and is 2.8 × smaller than WebRTC VAD and 17.1 × smaller than TEN VAD’s core library.  
- It runs causally on 10 ms frames with a real‑time factor of 0.00125, i.e., about 800× faster than real time on a single CPU core.  
- Accuracy is competitive with state‑of‑the‑art neural VADs: FA@5 % miss = 0.0777 (vs 0.0887 for Silero v5), ROC‑AUC = 0.9764 (vs 0.9684 for Silero v5), and it halves FA@1 % miss compared with Silero v5.  
- All learned parameters are reduced to 857 closed‑form Gaussian parameters (772 INT8‑quantized matrix entries plus 85 FP32 scalars), forming a 13‑class QDA scorer in an 8‑dimensional Fisher subspace.  
- The authors’ ablation study shows that explicit acoustic invariances, fast‑vs‑slow timescale decoupling, and multi‑modal class geometry drive the high performance of this ultra‑lightweight VAD.

## Sources

- [Detecting speech without AI in just 18 KiB of C](https://arxiv.org/abs/2612.49265)
- [Outperforming Rust's HashMap with 300 Lines of C](https://fredric-cover.me/outperforming-rusts-hashmap-with-300-lines-of-c/)
- [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base)
