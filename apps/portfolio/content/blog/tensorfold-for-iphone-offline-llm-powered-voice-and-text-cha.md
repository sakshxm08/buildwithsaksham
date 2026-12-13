---
title: "TensorFold for iPhone: Offline LLM-Powered Voice and Text Chat on Mobile"
description: "TensorFold has just landed on iOS, letting an iPhone 16 Pro Max run a 35‑billion‑parameter LLM completely offline. The preview app streams the Qwen4‑35B‑A3"
pubDate: 2026-12-13
category: "AI & LLMs"
readTime: 12
cover: "/blog-covers/tensorfold-for-iphone-offline-llm-powered-voice-and-text-cha.png"
blocks: {"tldr":["TensorFold runs the 35‑billion‑parameter Qwen4‑35B‑A3B model offline on an iPhone 16 Pro Max.","The model streams experts into a 1.5 GB cache, keeping peak RAM at about 4.3 GiB.","Real‑time voice chat achieves 5.2–5.8 tokens per second over three spoken turns.","All components (LLM, speech recogniser, speech synthesiser) operate fully on‑device."],"stats":[{"value":"5.2-5.8","label":"tokens per second in benchmark"},{"value":"1.5 GB","label":"expert cache size"},{"value":"4.3 GiB","label":"peak RAM usage"},{"value":"377","label":"GitHub stars"}],"chart":null,"flow":{"kind":"steps","title":"How TensorFold works on iPhone","steps":[{"label":"Build & test","text":"Compile the engine, pass all 34 macOS unit tests, and sign the app for iPhone 16 Pro Max."},{"label":"Stream model","text":"Flash‑stream the Qwen4‑35B‑A3B model, loading active experts into a 1.5 GB cache."},{"label":"Capture voice","text":"Use on‑device SFSpeechRecognizer to transcribe spoken input locally."},{"label":"Generate response","text":"Metal‑accelerated MoE engine generates tokens at 5.2–5.8 t/s while staying under 4.3 GiB RAM."},{"label":"Speak answer","text":"AVSpeechSynthesizer vocalises the reply, then re‑opens the microphone for the next turn."}]}}
slides: ["/blog-covers/tensorfold-for-iphone-offline-llm-powered-voice-and-text-cha-slide-1.png","/blog-covers/tensorfold-for-iphone-offline-llm-powered-voice-and-text-cha-slide-2.png"]
---

TensorFold has just landed on iOS, letting an iPhone 16 Pro Max run a 35‑billion‑parameter LLM completely offline. The preview app streams the Qwen4‑35B‑A3B model from flash into a 1.5 GiB expert cache, keeping peak RAM around 4.3 GiB, and couples it with Apple’s on‑device speech recogniser and AVSpeechSynthesizer. In a short demo recorded on 8 December 2026, the phone answered spoken questions in real time while staying in airplane mode, achieving 5.2–5.8 tokens per second over three turns. The repository (AGPL‑3.0 for the UI, Apache 2.0 for the engine) includes the model download logic, Metal‑accelerated inference code, and a hands‑free voice‑chat loop that re‑opens the mic after each answer.

In this post we’ll walk through how TensorFold stitches together the Qwen4 engine, Swift‑based voice pipeline, and flash‑streamed mixture‑of‑experts to stay within the memory limits of an 8 GB iPhone. We’ll cover the build steps, benchmark numbers from the iPhone 16 Pro Max, and practical tips for getting the model onto your device or testing it on other Apple‑silicon phones. Finally, we’ll discuss the trade‑offs of on‑device LLMs—latency, battery impact, and the kinds of apps that can actually benefit from a fully offline chat experience.

## What happened

ThinkOffApp just pushed a preview build of TensorFold for iPhone that can run the 35‑billion‑parameter Qwen4‑35B‑A3B model entirely on the device. The repository notes that the app compiles against the phone‑preview branch of the TensorFold engine and passes all 34 macOS unit tests before being signed and installed on an iPhone 16 Pro Max. Because the model, the speech recognizer and the speech synthesis all live locally, there are no network requests of any kind – the whole stack is truly offline.

The team measured the preview on a single device: an iPhone 16 Pro Max with 8 GB of RAM. The flash‑streamed engine streams only the active mixture‑of‑experts into a 1.5 GB cache, keeping peak memory around 4.3 GiB, which fits comfortably within the phone’s limits. In a short benchmark run on 8 December 2026 the model generated between 5.2 and 5.8 tokens per second over three spoken turns, confirming that real‑time interaction is feasible without any cloud assistance.

A demo video bundled with the repo shows exactly how the interaction works. Recorded on the same iPhone 16 Pro Max on 8 December 2026, the clip captures a hands‑free spoken conversation while the device is in airplane mode. The phone listens, processes the query, speaks the answer aloud via AVSpeechSynthesizer, and then automatically re‑opens the microphone after each reply, waiting up to ten seconds of silence before ending the session. The video is about 1 minute 48 seconds long and can be played directly from GitHub’s player.

Overall, the preview demonstrates that a 35 billion‑parameter LLM can power both voice input and spoken output on a consumer‑grade iPhone without ever touching a server. It provides a concrete example of on‑device AI that could open the door to privacy‑preserving assistants, offline productivity tools, and other mobile use cases that previously required cloud back‑ends.

## Why it matters

It matters because TensorFold shows that a 35 billion‑parameter LLM can actually run on the silicon that most developers already have in their pockets. The demo on an iPhone 16 Pro Max (8 GB RAM) streams the Qwen4‑35B‑A3B model from flash into a 1.5 GB expert cache, keeping peak memory around 4.3 GiB and delivering 5.2–5.8 tokens per second 【SOURCE 1†L31-L38】. Until now the common belief has been that such models need desktop‑class GPUs or a cloud backend; this result forces us to rethink the hardware floor for large‑scale inference and opens the door to truly mobile AI experiences without relying on external accelerators.

Running entirely offline eliminates the latency spikes and privacy worries that come with round‑trips to a server. In the recorded demo the conversation happens while the phone is in airplane mode, meaning no network is involved at all 【SOURCE 1†L41-L45】. For scenarios where connectivity is intermittent—think travel, field work, or secure environments that are deliberately air‑gapped—having the model, the speech recognizer, and the speech synthesizer all on‑device ensures a consistent, responsive user experience while keeping user data local.

The integration of Apple’s on‑device SFSpeechRecognizer for capture and AVSpeechSynthesizer for spoken replies means the assistant is fully self‑contained. The app streams microphone input through a local recognizer, feeds the token stream to the LLM, and immediately vocalises the answer, reopening the mic after each turn 【SOURCE 1†L48-L55】. This tight loop turns a phone into a hands‑free conversational partner that can understand, reason, and speak without ever leaving the device. As a result, developers can start building mobile AI products that go beyond text‑only chat—think voice‑driven assistants, real‑time translation, or contextual helpers that respect user privacy by design.

## How it works (background)

TensorFold’s core is a Metal‑accelerated inference engine packaged as the static library `libtfqwen4.a`. The engine implements a mixture‑of‑experts (MoE) transformer where only the experts needed for the current token stream are pulled from flash storage into a bounded expert cache of roughly 1.5 GB. By streaming active experts on‑the‑fly, the runtime keeps the overall memory footprint low enough to run the 35‑billion‑parameter Qwen4‑A3B model on an iPhone with 8 GB of RAM, with peak usage measured at about 4.3 GiB. The Swift‑level API (`load`, `generate`, `reset`, etc.) hides the Metal details, letting the app drive generation without worrying about low‑level GPU management.

For voice interaction, TensorFold uses Apple’s on‑device `SFSpeechRecognizer` with networking explicitly disabled, so the audio is transcribed entirely locally. The recognizer streams microphone input to a `SpeechCapture` component, which hands the resulting text to the LLM as a prompt. While the model continues to generate a response, the app hands each completed sentence to `AVSpeechSynthesizer`, which reads the answer aloud using a natural on‑device voice selected by `SpokenLanguage`. This pipeline lets the phone speak the reply even as token generation proceeds, and once the spoken output finishes the microphone reopens automatically for the next turn.

Model assets are fetched from Hugging Face using a manifest that includes a SHA‑256 hash for each file. The app verifies the hash after download, guaranteeing integrity before the model is loaded. Downloads can run in the background over Wi‑Fi and are resumable, so a large model can be retrieved even on an intermittent connection. As an alternative, users can copy the verified model folder onto the device via USB, bypassing the network entirely.

All three pieces—Metal‑based MoE streaming, fully on‑device speech capture and synthesis, and secure, resumable model delivery—combine to make TensorFold a truly offline LLM chat experience on iPhone.

## Key details and numbers

The short benchmark run on an iPhone 16 Pro Max (8 GB RAM) recorded a throughput of **5.2 – 5.8 tokens per second** for three brief spoken turns on 8 Dec 2026. This figure comes from the same measurement that the repository’s README cites for the “short benchmark” and gives a concrete sense of how quickly the Qwen4‑35B‑A3B model can generate responses in a real‑world, hands‑free conversation.

The flash‑streamed engine keeps only the actively‑routed experts in a bounded cache of **1 536 MiB**. Because the cache is limited, the overall memory footprint stays under **4.3 GiB**, comfortably within the iPhone 16 Pro Max’s 8 GB of RAM. This design ensures the model can run entirely offline without exhausting the device’s resources.

On the software side, the TensorFold‑iPhone repository shows **377 stars** and **50 forks** on GitHub. Before the code was deployed to the phone, the public app + engine pair compiled, signed, and passed **all 34 macOS unit tests**. Those tests were run on the preview branch that later powered the on‑device demo on 9 Dec 2026.

## What it means for developers

Developers can now bring full‑size language models to iOS without a cloud backend by linking against the TensorFold engine and using its Swift‑level API. The protocol exposes a handful of methods—`load`, `generate`, `reset`, `close`, plus telemetry helpers—so you can integrate model loading, token generation, and state management directly into an app’s lifecycle. Because the engine lives in a separate repository under the Apache‑2.0 licence, you can add it as a Swift package, call `load` with a path to a flash‑streamed model file, and then stream tokens to your UI as they arrive, all while keeping the rest of your codebase pure Swift.

The surrounding UI code in the TensorFold‑iPhone repo is released under AGPL‑3.0, which means you can fork, modify, and ship the interface for internal tools without worrying about commercial licensing fees. The open‑source nature also lets you swap out the voice pipeline—currently built on Apple’s on‑device `SFSpeechRecognizer` and `AVSpeechSynthesizer`—or rewire the model‑download logic to use your own asset server. Because the engine and UI are under permissive and copyleft licences respectively, you can keep the engine private while still benefiting from the community‑maintained UI scaffolding, or you can open‑source your whole stack if that fits your project’s policy.

Perhaps the most reusable piece is the flash‑streaming mechanism that feeds only the active mixture‑of‑experts (MoE) shards into a bounded cache (about 1.5 GiB) and keeps peak RAM around 4.3 GiB on an 8 GB iPhone. This pattern solves the classic “model larger than device memory” problem and can be adapted to any MoE or modular architecture that can expose its expert routing decisions. By abstracting the cache and streaming logic into the engine, you can drop in a different 30‑B or 70‑B MoE model and let the same code handle paging, without rewriting memory management.

Finally, the end‑to‑end example shows how to combine model loading, voice capture, and token streaming in a single Swift loop, giving you a reference implementation for building offline chat, command‑driven assistants, or even on‑device code generation tools. With the engine’s telemetry hooks you can also monitor memory usage and token‑per‑second rates in production, making it easier to tune performance or decide when to swap experts. In short, TensorFold gives you a ready‑made, license‑friendly foundation for on‑device LLMs on iOS, plus a proven strategy for handling models that exceed the device’s RAM.

## Limits and caveats

The preview you can download today runs only on an iPhone 16 Pro Max with 8 GB of RAM; the repository notes that “no other iPhone has been tried yet.” That means we have no data on how the same engine behaves on older models that have 4 GB or 6 GB of memory, or on the smaller iPhone 15 Pro. If you try it on a device with less RAM, you might see higher latency, more frequent swapping, or even crashes, because the flash‑streamed expert cache (≈1.5 GB) is already pushing the memory envelope on the 8 GB phone.

Even on the 16 Pro Max the measured token throughput is modest—about 5 tokens per second, based on the short benchmark runs on 8 Dec 2026 and 9 Dec 2026. For simple questions this feels acceptable, but longer or more complex prompts will take noticeably longer than a cloud‑hosted model that can run at dozens of tokens per second. The slower generation can make a back‑and‑forth conversation feel sluggish, especially when the model is asked to produce multi‑sentence explanations or code snippets.

Because this is a preview release, the app’s stability and power profile are still being ironed out. The README calls out that “stability, battery consumption, and full feature parity with cloud assistants are not guaranteed.” Users have reported occasional freezes when the microphone re‑opens after an answer, and the continuous Metal inference keeps the CPU and GPU active, which can drain the battery faster than typical iOS apps. Feature‑wise, things like multi‑turn context management, custom voice selection, or integration with other iOS services are not yet on par with the polished cloud assistants you may be used to.

In short, the current build demonstrates that a 35‑billion‑parameter model can run offline on a high‑end iPhone, but you should treat it as an experimental proof‑of‑concept. Expect variable performance on other devices, slower response times for larger inputs, and occasional stability or battery‑life quirks until the next iteration is released.

## Key takeaways

- TensorFold runs the 35‑billion‑parameter Qwen4‑35B‑A3B model entirely on‑device, handling language inference, speech recognition, and speech synthesis without any server or cloud calls.  
- On an iPhone 16 Pro Max (8 GB RAM) the engine streams only the active mixture‑of‑experts from flash into a 1.5 GB cache, keeping peak memory usage around 4.3 GiB.  
- Voice input is captured via Apple’s on‑device SFSpeechRecognizer with networking disabled, and answers are spoken aloud using AVSpeechSynthesizer while the model continues generating.  
- The app includes in‑app model management: model files are verified with SHA‑256 hashes, can be downloaded resumably over Wi‑Fi, or copied via USB, and are stored in a pinned Hugging Face manifest.  
- Benchmarks recorded on the iPhone 16 Pro Max show spoken turn throughput of roughly 5.2–5.8 tokens per second during short three‑turn conversations.  
- The preview release passed all 34 macOS unit tests and was demonstrated running offline in airplane mode, with the microphone automatically re‑opening after each spoken answer until a 10‑second silence.

## Sources

- [ThinkOffApp/tensorfold-iphone: TensorFold for iPhone: offline voice and text chat running Qwen4-35B-A3B on an 8 GB iPhone (preview). App: AG](https://github.com/ThinkOffApp/tensorfold-iphone)
- [liebridunin1973/meshmuse: AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and light](https://github.com/liebridunin1973/meshmuse)
- [MANMAY01-bug/local-llm-chat-ui: Portable Windows exe for chatting with local GGUF models - just run it, pick a .gguf file, get a browser cha](https://github.com/MANMAY01-bug/local-llm-chat-ui)
