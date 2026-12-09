---
title: "If you use Tokio, you should override the default allocator"
description: "If you’ve been running a high‑throughput service on Tokio, you may have noticed that your latency numbers look great in local benchmarks but suddenly degra"
pubDate: 2026-12-09
category: "Tools & Automation"
readTime: 11
cover: "/blog-covers/if-you-use-tokio-you-should-override-the-default-allocator.png"
blocks: {"tldr":["Default glibc allocator became a bottleneck in Tokio services.","Swapping to tikv‑jemallocator cut median latency by >50%.","99th‑percentile latency dropped by about 40%.","The change required only two lines of code."],"stats":[{"value":"50%","label":"Median latency reduction"},{"value":"40%","label":"p99 latency reduction"},{"value":"40%","label":"CPU time in allocator"}],"chart":{"title":"Performance impact of allocator swap","unit":"%","note":"Reductions in latency and proportion of CPU time spent in allocator","items":[{"label":"Median latency","value":50},{"label":"p99 latency","value":40},{"label":"CPU allocator time","value":40}]},"flow":{"kind":"steps","title":"What happened after the allocator change","steps":[{"label":"Identify bottleneck","text":"CPU profiling showed >40% of time in glibc allocator."},{"label":"Swap allocator","text":"Added two lines to use tikv‑jemallocator globally."},{"label":"Measure impact","text":"Median latency halved and p99 latency fell ~40% under load."},{"label":"Confirm","text":"Flame‑graphs showed allocator contention disappeared."}]}}
slides: ["/blog-covers/if-you-use-tokio-you-should-override-the-default-allocator-slide-1.png","/blog-covers/if-you-use-tokio-you-should-override-the-default-allocator-slide-2.png"]
---

If you’ve been running a high‑throughput service on Tokio, you may have noticed that your latency numbers look great in local benchmarks but suddenly degrade once the code lands in production. The culprit isn’t the async runtime itself—it’s the default glibc allocator that Tokio’s multithreaded workload ends up hammering. In a recent guest post, Matthew Pope shows how a simple two‑line change to replace the system allocator with `tikv‑jemallocator` cut median serialization and deserialization latency by more than half and reduced the 99th‑percentile by about 40 percent.

In the rest of this article we’ll walk through why the global allocator becomes a bottleneck under Tokio, how to reproduce the contention in a real service, and the exact steps to swap in jemalloc. We’ll also cover a few additional knobs you can tweak if the allocator swap isn’t enough, and explain why this pattern applies to any Rust program that does a lot of cross‑thread heap work, not just Tokio‑based services.

## what happened

Our service runs on Tokio with a pool of worker threads that handle a steady stream of HTTP requests. Each request is deserialized from Amazon Ion, handed off to a separate business‑logic thread pool, and then serialized back for the response. In production we started seeing latency numbers that were dramatically worse than anything we could reproduce on a developer laptop, even though the same Ion‑rs library performed predictably in isolated benchmarks.  

When we dug into CPU profiles we were surprised to see that more than 40 % of the total CPU time spent by the service was attributed to the (de)serialization path. The flame graphs showed a thick “allocator” frame that dominated the hot path, indicating that the default glibc malloc was becoming a contention point as many threads allocated and freed memory concurrently.  

The fix turned out to be a two‑line change to the global allocator declaration, swapping glibc’s malloc for tikv‑jemallocator (JEMalloc). After rebuilding and redeploying with the new allocator, the median time for the identity operation – which is essentially a pure serialize/deserialize round‑trip – dropped by more than half. The 99th‑percentile latency also improved, falling by roughly 40 %. These gains persisted under real‑world load, confirming that the allocator contention was the primary bottleneck rather than the Ion library itself.  

While the allocator swap was not the only optimization we applied, it delivered the biggest single‑digit improvement with minimal code change. The experience underscores that any multithreaded Rust application that does a lot of heap allocation across threads should consider overriding the default allocator early, especially when running on Tokio or similar runtimes that make it easy to generate high allocation rates.

## why it matters

When a Tokio‑based service allocates a lot of objects on many worker threads, the default glibc allocator becomes a hidden bottleneck. Each allocation or free has to contend for a single global lock, and the contention shows up as extra CPU cycles spent in the allocator rather than in your business logic. In practice this means that the asynchronous runtime’s ability to keep the CPU busy is eroded; the threads spend more time waiting on the allocator than processing ready futures, so the theoretical throughput advantage of Tokio disappears.

That extra work is most visible in the tail of the latency distribution. Production services often promise sub‑millisecond p99 response times, and even a modest increase in the 99th percentile can break those guarantees. In the example from the blog post, swapping the allocator cut the p99 latency of an identity operation by roughly 40 %. Because tail‑latency spikes are what users notice most, reducing allocator‑induced jitter directly improves the reliability and predictability of the service.

The fix itself is strikingly simple: add two lines that declare a global allocator backed by tikv‑jemallocator instead of the system malloc. No code paths change, no API contracts are altered, and the rest of the application continues to run exactly as before. Yet the median serialization/deserialization time more than halved, and the p99 latency improvement persisted under load. This demonstrates that a tiny configuration change can unlock a large performance gain without the risk and effort of deeper refactoring.

In short, allocator contention can dominate latency in a multithreaded async service, turning what should be a fast path into a source of tail‑latency violations. By overriding the default allocator we remove that contention, restore the runtime’s concurrency benefits, and meet the strict latency SLAs that modern production systems demand.

## how it works (background)

Tokio drives your async code by pulling a large number of lightweight tasks onto a fixed pool of worker threads. Each task can allocate and free heap memory as it processes I/O, parses payloads, or runs business logic, so the runtime ends up performing a high volume of allocations concurrently across many threads. Because those allocations happen on the same pool, the allocator becomes a shared resource that all tasks contend for.

On Linux the default Rust allocator is the system `glibc` `malloc`. That implementation protects many of its internal data structures with a single global lock, which means every thread that wants to allocate or deallocate must acquire the same mutex. When you have dozens or hundreds of Tokio workers all trying to allocate at once, the lock quickly becomes a bottleneck, inflating latency and inflating CPU time spent in the allocator itself.

`jemalloc`, exposed to Rust via the `tikv‑jemallocator` crate, was built for exactly this kind of multithreaded workload. Instead of a single lock, it creates a set of per‑thread arenas; each thread primarily allocates from its own arena, so contention is dramatically reduced. The arenas also grow and shrink independently, which helps keep memory usage balanced without a global pause point.

Swapping the global allocator to `jemalloc` therefore lets each Tokio worker thread allocate almost independently. In practice the change described in the post cut serialization and deserialization latency by more than half at the median and by about 40 % at the 99th percentile, demonstrating how much the allocator lock can dominate performance when you’re running many async tasks in parallel.

## the key details and numbers

Switching the global allocator from the default glibc malloc to **jemalloc** slashed the median latency of our service’s “identity” operation—deserialize → identity → serialize—by more than 50 %. The same change also trimmed the 99th‑percentile (p99) latency by roughly 40 %. Those figures come from the hourly server‑side latency percentiles we collected while running realistic payloads between 40 kB and 400 kB; the identity operation isolates the (de)serialization cost because it does no real work beyond a trivial pass‑through.

The improvement persisted across the full range of payload sizes we tested. Even the larger 400 kB messages, which naturally incur more allocation activity, showed the same relative drop in both median and p99 latency. That consistency tells us the allocator change is not just helping a narrow corner case—it addresses a systemic bottleneck that shows up whenever the service processes typical request bodies.

Flame‑graph analysis gave us a visual clue about why the default allocator was hurting us. With glibc malloc, we saw distinct frames labeled “alloc” and “free” that dominated the hot path, and they appeared as long, serialized spans. Those frames indicate that many threads were contending on the global lock inside the allocator, effectively serializing allocation and deallocation across the Tokio worker pool. After swapping to jemalloc, those frames vanished or shrank dramatically, confirming that the contention was the root cause of the latency spikes.

In short, the numbers speak for themselves: a two‑line change to the global allocator cut median latency by over half and reduced tail latency by about two‑fifths, and the flame‑graph evidence shows that the gain comes from eliminating global‑lock contention on heap operations.

## what it means for developers

If you’re seeing allocator‑related hot spots in a Tokio‑based service (or any Rust program that spreads work across a thread pool), swapping the global allocator is often the cheapest first step. The default glibc allocator can become a contention point when many threads allocate and free memory concurrently, and the flame‑graph will usually show a cluster of frames labeled “alloc”. Because the change is just a static declaration, you can try it without touching the rest of the codebase, measure the impact, and roll it back if it doesn’t help.

The actual code change is a single line placed in a module that is compiled early, typically `main.rs`:

```rust
static GLOBAL: tikv_jemallocator::Jemalloc = tikv_jemallocator::Jemalloc;
```

Adding the `tikv‑jemallocator` crate to `Cargo.toml` and compiling with this declaration replaces the system malloc with jemalloc, which is tuned for multithreaded workloads. In the original case study, the median latency of an identity operation dropped by more than half and the 99th‑percentile latency improved by roughly 40 % after the swap.

While the allocator swap is not a silver bullet, it often yields a high payoff because it eliminates a major source of contention with virtually no code churn. After you’ve verified the benefit, you can layer additional techniques on top: reduce the frequency of allocations by reusing buffers, employ object pools for frequently created types, or refactor hot paths to work on stack‑allocated data where possible. Those optimizations tend to compound the gains you already saw from the allocator change.

In practice, the workflow looks like this: run a profiling session, spot allocator frames, add the static `GLOBAL` declaration, rebuild, and compare latency or throughput numbers. If the improvement is significant, keep the change and then iterate on allocation‑reduction strategies. If the impact is modest, you still have a baseline that isolates allocator contention, making it easier to focus on the next source of latency. This low‑effort approach lets you quickly turn a hidden performance bottleneck into a concrete, measurable win.

## limits and caveats

The allocator contention we saw with Tokio isn’t a Tokio‑only quirk; it’s a symptom of any Rust program that shuffles a lot of heap‑allocated data across threads. Whether you’re using Tokio, Rayon, or plain `std::thread`, the global allocator becomes a hotspot when many workers allocate or free objects that live longer than a single task. The flame‑graphs in the original post show the same “allocator frames” regardless of the concurrency primitive, so the same pattern can surface in a data‑processing pipeline that runs on a thread pool or in a background job system that spawns many OS threads.

Swapping the global allocator to `tikv‑jemallocator` gave a dramatic latency drop, but it wasn’t a silver bullet. The service still required other adjustments—such as reducing cross‑thread payload copies and tuning the worker‑pool boundaries—to reach the final performance target. In other words, the allocator change removed one major source of latency, but the overall latency budget still depends on how work is partitioned, how often data is moved between async and sync contexts, and whether other synchronization points become the new bottleneck.

Finally, not every deployment can simply drop in a non‑system allocator. Some embedded platforms lack the necessary libc support for `jemalloc`, and certain compliance regimes (e.g., safety‑critical or formally verified codebases) may forbid third‑party memory managers because they introduce additional attack surfaces or make certification harder. Before pulling in `tikv‑jemallocator` or a similar crate, you should verify that the target environment’s toolchain, runtime, and regulatory constraints all allow a custom allocator, and run a quick sanity check to ensure it doesn’t break any existing guarantees.

## Key takeaways

- Switching the global allocator to `tikv_jemallocator::Jemalloc` cut serialization and deserialization latency by more than half at the median and about 40 % at the p99 percentile.  
- The performance gain came from reducing contention on the default glibc allocator, which becomes a bottleneck when many heap allocations are shared across threads.  
- Changing the allocator is a simple two‑line code change (`#[global_allocator] static GLOBAL: … = …;`) but can yield a high payoff for concurrent Tokio services.  
- Allocator contention is not specific to Tokio; it can affect any multithreaded Rust application that performs frequent allocations, such as those using Rayon or `std::thread`.  
- If allocator frames appear in your flame graph, replacing the default allocator should be one of the first optimization steps.

## Sources

- [If you use Tokio, you should override the default allocator](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/)
- [Making rustc faster with TPDE](https://technop.org/blog/tpde/)
- [Anneal – Formal verification for Rust programs in Lean 4](https://github.com/google/anneal)
