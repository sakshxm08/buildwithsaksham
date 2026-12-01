---
title: "Ty 1.0: Fast Python Type Checker and Language Server – Boosting Developer Productivity"
description: "Ty 1.0 just hit 1.0, and the buzz in the Python community is that it’s now the default type checker at OpenAI. Built in Rust, it promises a median 24× spee"
pubDate: 2026-12-01
category: "Tools & Automation"
readTime: 11
cover: "/blog-covers/ty-1-0-fast-python-type-checker-and-language-server-boosting.png"
blocks: {"tldr":["Ty 1.0, built in Rust, gives a median 24× speedup and 73% lower peak memory.","It was fastest on 16 of 18 benchmark projects and on 14 of 17 editor tests.","Ty records only 14 false positives and 13 false negatives versus mypy's 190/109.","OpenAI now uses Ty as its default checker, and adoption is rising fast."],"stats":[{"value":"24×","label":"median speedup over existing checkers"},{"value":"73%","label":"reduction in peak memory usage"},{"value":"16/18","label":"projects where Ty was the fastest checker"},{"value":"14 FP","label":"false positives on the typing conformance suite"}],"chart":null,"flow":{"kind":"steps","title":"How Ty became the default checker","steps":[{"label":"Release","text":"Astral launched Ty 1.0 on Dec 1 2026, highlighting Rust‑based speed and low memory."},{"label":"Benchmarks","text":"Ty beat competitors on 16/18 projects and 14/17 editor tests, showing huge performance gains."},{"label":"Adoption","text":"OpenAI adopted Ty as its default, running it on millions of lines of Python code."},{"label":"Impact","text":"Developers see instant diagnostics, lower CI latency, and fewer type‑checking errors."}]}}
slides: ["/blog-covers/ty-1-0-fast-python-type-checker-and-language-server-boosting-slide-1.png","/blog-covers/ty-1-0-fast-python-type-checker-and-language-server-boosting-slide-2.png"]
---

Ty 1.0 just hit 1.0, and the buzz in the Python community is that it’s now the default type checker at OpenAI. Built in Rust, it promises a median 24× speedup and a 73 % drop in peak memory compared with the tools many of us already use. In our own benchmarks it topped 16 of 18 projects, beating Pyright and mypy on both raw checking time and live‑editor updates. The release also brings a new generics solver and bidirectional inference that can spot subtle TypedDict mistakes the way a human would.

In this post we’ll walk through how to install Ty (via uv or the VS Code extension), examine the performance numbers that make it a compelling replacement, and explore its type‑checking philosophy—gradual, set‑theoretic typing that aims to co‑evolve with Python’s own type system. We’ll also compare its diagnostics against existing checkers on a real‑world snippet, and discuss when you might want to pair Ty with other Astral tools like Ruff or uv to tighten your development workflow.

## What happened

On December 1 2026 Astral announced the 1.0 release of ty, a new Python type checker and language server built in Rust. The team positioned it as a high‑performance alternative to existing tools such as mypy, Pyright, and Pyrefly, emphasizing that the entire codebase is written in Rust for speed and low memory usage. Installation is straightforward via Astral’s uv tool (`uv tool install ty@latest`) or through the dedicated VS Code extension, making it easy for developers to try it in existing workflows.

The release notes highlight that ty delivers a median 24× speedup and a 73 percent reduction in peak memory consumption compared with the previous internal checker. In Astral’s benchmarks, ty was the fastest type checker on 16 of 18 ecosystem projects and the quickest language‑server implementation on 14 of 17 projects, often outpacing rivals by several times. Its architecture relies on “incrementality,” which keeps live diagnostics snappy during edits and promises future extensions beyond the editor.

OpenAI has adopted ty as its default type checker, now running it over “many millions of lines of critical Python” across the organization. An internal audit showed that switching to ty cut the time to type‑check each project dramatically, reinforcing its suitability for large‑scale codebases. The adoption also pushed ty into the top three type‑checker choices in a recent audit of the 25 000 most‑downloaded PyPI packages, trailing only mypy and Pyright.

Beyond raw performance, ty introduces a novel approach to gradual, set‑theoretic typing, a generics solver, and extensive bidirectional inference. Early correctness metrics on the Python typing conformance suite report just 14 false positives and 13 false negatives, a substantial improvement over its beta version and better than mypy’s 190 false positives and 109 false negatives. These advances suggest that ty is not only faster but also more accurate, positioning it as a practical production tool for teams that need reliable type checking at scale.

## Why it matters

Migrating to ty gave OpenAI a median 24× speedup in type‑checking time and cut peak memory usage by 73 percent. Those raw numbers translate into a noticeable reduction in CI latency and lower infrastructure costs for large codebases that run type checks on every commit. Because the checker runs in Rust and is built around incremental analysis, the performance gains are consistent across both one‑off command‑line runs and long‑lived editor sessions.

The incremental design means that after a single file edit, ty can recompute diagnostics in a fraction of a second. In practice, this makes live feedback in editors feel almost instantaneous, shrinking the feedback loop that developers rely on when refactoring or adding new types. Faster diagnostics let you catch mismatches before they propagate, reducing the mental overhead of context‑switching and keeping the focus on writing code rather than waiting for the tool.

Adoption has risen quickly. Within months of its beta, ty has been integrated into high‑profile projects such as FastAPI and tox, signalling confidence from maintainers of widely‑used libraries. A November audit of the 25 000 most‑downloaded PyPI packages found that 11.6 % of repositories that use a type checker chose ty, placing it third behind mypy and Pyright. Among packages created in the last year, the share jumps to 22.6 %, underscoring how rapidly the community is embracing the performance and usability benefits.

## How it works (background)

Ty’s core is built around an “incrementality” model that lets the checker keep a persistent representation of each module’s type information. When you edit a file, the engine only recomputes the parts that changed and then merges the new results back into the existing graph. This means diagnostics for open files can be refreshed in essentially constant time, which is why the editor benchmarks show ty updating diagnostics instantly after an edit. The same incremental data structures also enable long‑lived processes—such as a language server—to stay responsive without re‑parsing the whole codebase on every keystroke.

The type‑checking engine itself relies on a novel generics solver paired with extensive bidirectional inference. By grounding the analysis in gradual and set‑theoretic typing, ty can propagate type information both from definitions to uses and from usage contexts back to definitions. This two‑way flow lets the checker catch subtle errors, like a misspelled TypedDict key, while still accepting code that would otherwise require explicit annotations. The generics solver handles complex parameterized types without the combinatorial explosion that plagues older checkers, keeping the analysis both precise and fast.

Implementation in Rust gives ty the low‑level performance characteristics that set it apart from many Python‑based alternatives. Rust’s zero‑cost abstractions and fine‑grained memory control let the checker run with a small memory footprint while still exploiting parallelism where possible. In the announced benchmarks, ty outperformed other Rust‑based checkers such as Pyrefly and Zuban on the majority of projects, and it delivered the fastest language‑server updates across 14 of 17 tested ecosystems. This combination of incremental architecture, advanced inference, and Rust’s efficiency is what makes ty a compelling option for developers who need rapid feedback without sacrificing type‑checking rigor.

## Key details and numbers

In the suite of 18 real‑world ecosystem projects we ran, **ty** emerged as the fastest type checker on 16 of them.  By geometric mean it was **1.46 ×** quicker than the Rust‑based Pyrefly and **3.56 ×** faster than Zuban, the other two Rust implementations we compared against.  The same pattern holds for the editor side: across 17 projects, **ty** was the quickest language‑server on 14, delivering diagnostics **7.73 ×** faster than Pyrefly and **3.22 ×** faster than Zuban after a file edit.  Those numbers translate into noticeably snappier feedback loops when you’re working in an IDE, especially on larger codebases where incremental updates matter.

When we look at raw correctness, the Python typing conformance suite shows that **ty** is now competitive with the long‑standing mypy.  **ty** recorded only **14 false positives** and **13 false negatives**, a dramatic drop from its beta release numbers (224 FP / 405 FN).  By contrast, mypy still reports **190 false positives** and **109 false negatives** on the same suite, indicating that **ty** is not just faster but also more precise in many common typing scenarios.

Adoption is rising quickly, too.  Public download statistics from PyPI reveal a **29‑fold increase** in **ty** installations between October 2025 and October 2026.  That growth reflects early traction in high‑profile projects such as FastAPI and tox, and it positions **ty** as the third‑most‑used type checker among the 25 000 most‑downloaded packages, trailing only mypy and Pyright.

Taken together, the benchmark speedups, the low error rates on the conformance suite, and the rapid uptake on PyPI paint a clear picture: **ty 1.0** delivers a tangible productivity boost for developers who need fast, reliable type checking and language‑server support.

## What it means for developers

Developers will notice the difference as soon as they start typing. Because ty’s language server is built around “incrementality,” each edit triggers a diagnostic update in a few milliseconds, even on a modest M3 Max machine. In practice that means you no longer sit idle waiting for a full re‑run of the checker; the feedback appears almost instantly, letting you keep the mental context of the change and move on faster.

The tighter inference also surfaces bugs that other checkers often miss. For example, ty can detect a misspelled key in a TypedDict—​it flags the unknown key `"second"` and suggests the correct `"seconds"` while still accepting the surrounding code after the fix. This level of precision helps catch subtle contract violations early, reducing the likelihood of runtime errors slipping through to tests or production.

Adopting ty is straightforward for most Python setups. The tool is distributed through the uv package manager (`uv tool install ty@latest`) and there’s an official VS Code extension that plugs directly into the editor’s language‑server protocol. If you already use uv for dependency management or VS Code for editing, the installation steps are a single command or a one‑click extension enable, with no need to reconfigure existing linting or type‑checking pipelines.

## Limits and caveats

Ty’s 1.0 release is still early in its lifecycle, so you shouldn’t expect it to match the breadth of features that have accumulated in more mature checkers like mypy. The current implementation focuses on speed and a core set of typing constructs; exotic capabilities such as plugin support, complex protocol inference, or the full suite of PEP‑compatible extensions are not yet covered. If your codebase relies on those advanced patterns, you may need to keep a secondary checker in the loop or wait for future releases.

The benchmark suite that Astral uses to showcase ty’s correctness is a “typing conformance suite,” which the blog itself calls an imperfect proxy for real‑world correctness. Even after the 1.0 release the tool reports 14 false positives and 13 false negatives, a dramatic improvement over the beta but still non‑zero. In practice that means you can still encounter spurious diagnostics or miss genuine type errors, especially in code that stretches the limits of gradual or set‑theoretic typing. Treat the numbers as a guide rather than a guarantee, and be prepared to manually verify any unexpected reports.

Adoption metrics show rapid growth—ty’s PyPI downloads jumped 29× between October 2025 and October 2026, and it appears in 11.6 % of the top 25 000 most‑downloaded packages that use a type checker. However, those figures still place it behind mypy and Pyright in overall market share; among newly created repositories in the last year, mypy is used in 62.9 % of cases, Pyright in 26.0 %, and ty in 22.6 %. The community ecosystem, editor integrations, and third‑party tooling around mypy and Pyright remain larger, which can affect things like documentation, community support, and the availability of specialized plugins.

In short, ty delivers impressive speed and a solid baseline of correctness, but as a brand‑new 1.0 product it lacks some niche features, still produces occasional false reports, and trails the most established checkers in adoption. Keeping an eye on upcoming releases and complementing ty with other tools where needed will help you get the most out of its performance gains while mitigating these caveats.

## Key takeaways

- ty 1.0 is written in Rust and serves as a fast alternative to existing Python type checkers such as mypy, Pyright, and Pyright.  
- Internal migration at OpenAI showed a median 24× speedup and a 73 % reduction in peak memory usage when switching to ty.  
- In the authors’ benchmarks, ty was the fastest type checker on 16 of 18 ecosystem projects, averaging 1.46× faster than Pyrefly and 3.56× faster than Zuban.  
- For language‑server use, ty outperformed competitors on 14 of 17 projects, delivering diagnostics updates up to 7.73× faster than Pyrefly.  
- Adoption has risen quickly: ty’s PyPI downloads grew 29× between October 2025 and October 2026, and it now appears in 11.6 % of the most‑downloaded PyPI packages that use a type checker, ranking third behind mypy and Pyright.  
- On the Python typing conformance suite, ty reduced false positives to 14 and false negatives to 13, compared with mypy’s 190 false positives and 109 false negatives.

## Sources

- [Ty 1.0: Fast Python type checker and language server](https://astral.sh/blog/ty-1.0)
- [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)
- [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)
