---
title: "Chromium Joins F-Droid: What This Means for Mobile Web Development"
description: "Chromium — the open‑source engine behind Google Chrome — just landed in F‑Droid, the free‑software Android app store. The build isn’t an official Google re"
pubDate: 2026-12-31
category: "Open Source"
readTime: 11
cover: "/blog-covers/chromium-joins-f-droid-what-this-means-for-mobile-web-develo.png"
blocks: {"tldr":["F‑Droid now offers a free‑software Chromium build (org.chromium.chrome.fdroid).","It swaps Google Play Services for microG and strips proprietary components.","The engine, V8 and rendering are identical to upstream Chromium release.","Google endpoints (updates, autofill, search) are enabled by default but can be disabled."],"stats":[{"value":"160","label":"Chromium version (matches upstream)"},{"value":"API29","label":"Minimum Android SDK (Android 10)"},{"value":"arm64","label":"Compiled ABI"},{"value":"2d","label":"Typical lag after Google release"}],"chart":null,"flow":{"kind":"steps","title":"How the F‑Droid Chromium package is created","steps":[{"label":"Source checkout","text":"Pull the matching Chromium tag from the upstream release feed."},{"label":"Apply F‑Droid patches","text":"Replace Google Play Services with microG and strip proprietary libraries."},{"label":"Compile & sign","text":"Build the APK for arm64‑v8a, sign it with F‑Droid keys."},{"label":"Publish","text":"Upload the APK to the F‑Droid repository for automatic updates."},{"label":"User config","text":"Users can disable remaining Google connections in the app settings."}]}}
slides: ["/blog-covers/chromium-joins-f-droid-what-this-means-for-mobile-web-develo-slide-1.png","/blog-covers/chromium-joins-f-droid-what-this-means-for-mobile-web-develo-slide-2.png"]
---

Chromium — the open‑source engine behind Google Chrome — just landed in F‑Droid, the free‑software Android app store. The build isn’t an official Google release; it’s compiled from Chromium’s source with a few tweaks to satisfy F‑Droid’s “free‑software only” policy, such as swapping Google Play services for microG and stripping out components like Google Play Core and ML Kit. The first‑run screens are also skipped, so no usage or crash reports are sent by default. Apart from those changes, the rendering engine and settings remain identical to the upstream Chromium you’d find on desktop browsers, and each stable release appears a day or two after Google pushes an update.

In this post we’ll walk through what the F‑Droid Chromium package actually contains, how the microG substitution affects typical web‑development workflows, and which Google services (component updates, autofill, default search) still reach out by default. We’ll also compare the F‑Droid build to the regular Chrome/Chromium apps on Android, discuss the implications for privacy‑focused mobile web projects, and outline the steps you’ll need to take if you want to replace the default search engine or disable the remaining Google connections.

## What happened

An unofficial Chromium build for Android has just landed in the F‑Droid repository. The package, listed under `org.chromium.chrome.fdroid`, is not an official Google product; it is assembled from the upstream Chromium source code by the F‑Droid community. All of the heavy lifting is done with a set of build scripts that live in a public GitHub repo (https://github.com/AcideFluorhydrique/chromium-fdroid), so anyone can inspect exactly how the APK is produced.

The build process starts with the same Chromium source tree that Google uses for Chrome, but the scripts apply a few F‑Droid‑specific tweaks. MicroG replaces Google Play services, and components that depend on proprietary Google libraries—such as Google Play Core, ML Kit, and the Impress framework—are stripped out or replaced with empty stubs. First‑run screens that would normally collect usage statistics are also skipped, keeping the default telemetry off. Aside from these substitutions, the rendering engine, JavaScript engine, and most settings remain identical to the upstream Chromium release.

Each stable Chromium version is compiled automatically for F‑Droid, typically within a day or two of Google’s public Chrome release. The automation watches the official Chromium release feed, checks out the matching tag, runs the F‑Droid build scripts, and publishes the resulting APK to the repository. Because the pipeline is fully scripted, the F‑Droid package stays in sync with the upstream project without manual intervention.

While the APK is built from free software and signed by F‑Droid, it still contacts Google services by default—for component updates, the autofill server, and the built‑in search engine. Users can disable or replace these services in the app’s settings, but the core browser experience—HTML rendering, CSS support, and JavaScript performance—matches the official Chromium release.

## Why it matters

Providing a free‑software Chromium build on F‑Droid gives Android users who rely on that repository a genuine alternative to the Google‑maintained Chrome app. Because the package is compiled from the upstream Chromium source, the rendering engine, JavaScript engine and core browser features remain identical to what you’d get in Chrome, but the distribution channel is completely independent of Google Play. This matters for anyone who prefers to keep their device’s app ecosystem open, especially in regions or environments where Play Store access is restricted or where policy mandates the use of only free‑software applications.

The F‑Droid build swaps out Google Play Services for microG, a reimplementation that satisfies the same APIs without pulling in proprietary binaries. As a result, developers can ship and test web‑centric Android apps without the hidden dependencies that Chrome brings, such as the Play Core library, ML Kit or the default Google search integration. Users who are concerned about background data collection also benefit: the first‑run consent screens are skipped, so automatic usage and crash reporting stay off unless you enable them manually.

Because the APK is signed by F‑Droid, you get a cryptographic guarantee that the binary you install matches the exact source tarball listed in the repository. The signing process is transparent and reproducible; each stable Chromium release is built automatically a day or two after Google’s upstream release, and the signature ties the compiled package to the source code hosted on the F‑Droid build scripts. This assurance eliminates the risk of a tampered binary slipping into the distribution chain, which is a key concern for developers who need to trust the toolchain they ship to users.

## How it works (background)

F‑Droid can’t ship Google Play Services, so the Chromium build swaps them out for microG. microG is a clean‑room re‑implementation that mimics the Play Services APIs without pulling in any proprietary code. Because the underlying interfaces are present, most apps that only need the public API surface continue to run, but anything that reaches for the hidden parts of Play Services simply won’t find them.

The most visible impact is the removal of features that depend on those hidden services. In this Chromium package Google Play Core (used for in‑app updates), ML Kit (on‑device machine‑learning APIs), and Impress (the in‑app advertising layer) are stripped out at build time. If a web page or extension tries to call into those components, the call silently fails or falls back to a no‑op implementation, which is why you won’t see the usual “install update” prompts or ML‑powered suggestions.

To keep the binary free of any lingering Google dependencies, the build script replaces every Google library that Chromium would normally link against with an empty stub. Those stubs satisfy the linker but contain no code, so the resulting APK has no runtime hooks into Google’s telemetry pipelines. The first‑run experience is also trimmed: the usual terms‑of‑service dialog, the usage‑statistics opt‑in, and the crash‑report consent screens are omitted, ensuring that the app starts without sending any data back to Google unless you explicitly enable a service later.

All the core Chromium components—Blink, V8, the networking stack—remain untouched, so rendering performance and web‑compatibility are identical to the upstream build. The only difference is that any functionality that required Google’s proprietary services is simply absent, giving you a fully free, privacy‑respecting browser for Android.

## Key details and numbers

The F‑Droid repository currently hosts Chromium 160.0.8195.60, which was added on 23 December 2026. This build follows the same automated pipeline that F‑Droid uses for each stable Chromium release, pulling the source tarball from the upstream project and applying the free‑software‑only patches required for the store. The version number matches the upstream Chrome 160 release, so developers can expect the same rendering engine and feature set as the official Android build, minus the proprietary components.

The package is compiled for the arm64‑v8a ABI and declares a minimum SDK of Android 10 (API 29). That means it will run on the vast majority of devices still receiving updates, while newer ARM‑64 phones get the full performance benefits of the native code. Because the build is signed by F‑Droid, the APK can be installed directly from the client and will receive automatic updates through the store, keeping the browser in sync with upstream security patches.

Even though the F‑Droid build strips out Google Play services, Google‑specific libraries, and replaces microG where possible, the browser still reaches out to Google endpoints by default. It contacts Google for component updates (e.g., update.googleapis.com), language‑translation data (translate.googleapis.com), the autofill service (content‑autofill.googleapis.com), and uses Google as the default search engine and new‑tab provider (www.google.com). These connections can be disabled in settings, but they are enabled out of the box, which is an important consideration for privacy‑focused mobile web projects.

## What it means for developers

For mobile web developers the F‑Droid Chromium build gives us a way to run the exact same rendering engine that powers Chrome, but from a reproducibly built, free‑software package. Because the APK is assembled directly from Chromium’s source tarball using the scripts in the AcideFluorhydrique repo, we can verify that the binary matches the upstream code and that no hidden changes have slipped in. This parity means that layout, CSS, and JavaScript behavior we see on the desktop Chrome browser will be reproduced on the device without having to rely on a proprietary build.

One practical benefit is that the first‑run screens—including the terms‑of‑service prompt and the opt‑in for usage statistics—are deliberately skipped in the F‑Droid variant. As the F‑Droid description notes, “the first‑run screens … are skipped, so usage and crash reports stay off.” By eliminating background telemetry, we get a cleaner sandbox for performance testing: page load timings, memory profiling, and battery impact measurements are not polluted by data‑collection threads that would otherwise run in the background.

The build also leaves the browser’s settings intact, so we can replace the default Google search engine with any endpoint we choose. The F‑Droid page explicitly states, “You can change the search engine in Settings,” which lets us point the address bar at self‑hosted or privacy‑focused services such as SearXNG or DuckDuckGo. This flexibility is handy for testing how our sites behave when the user’s search provider does not inject personalized results or tracking parameters.

Overall, the free‑software Chromium on F‑Droid gives us a trustworthy, telemetry‑free, and configurable test platform that mirrors the production Chrome engine while respecting the same‑origin and privacy constraints we care about in modern mobile web development.

## Limits and caveats

The F‑Droid Chromium build still reaches out to Google’s infrastructure unless you explicitly change the defaults. On first launch it contacts the usual component‑update endpoints (for example `update.googleapis.com` and `clients2.google.com`), the autofill server (`content‑autofill.googleapis.com`), and the Google search engine that ships as the default new‑tab page. Those connections are baked into the upstream code, so the app will continue to send telemetry‑type requests unless you replace the search engine or disable the services in Settings.  

Because the package swaps Google Play Services for microG, any APIs that depend on the official Play Services stack are either missing or only partially functional. Features such as push notifications, location‑based services, or the Play Core dynamic‑module loader may simply not work, and web apps that rely on those APIs (for example, Progressive Web Apps that use the Play Services‑backed `navigator.credentials` or `PushManager`) can degrade gracefully or fail outright. The build also strips out Google ML Kit and other proprietary libraries, so any site that expects those on‑device models will fall back to server‑side processing or show errors.  

It’s important to remember that this is an unofficial build. The F‑Droid team compiles Chromium from the upstream source using their own scripts, but Google and the Chromium project do not endorse or support it. Consequently, bug reports belong on the F‑Droid GitHub repository (the same place the build scripts live) rather than the official Chromium bug tracker. If you encounter crashes, missing features, or update‑related problems, file them there; the upstream maintainers are not obligated to see or fix them.  

In practice, the experience is very close to stock Chromium in terms of rendering and core settings, but the lingering Google connections, the partial loss of Play‑Services‑backed functionality, and the unofficial support model mean you should test any web‑app integrations thoroughly before relying on this build for production‑grade mobile development.

## Key takeaways

- The F‑Droid package provides an unofficial Chromium build for Android that replaces Google Play services with microG, removing features that depend on those services.  
- Google‑specific components such as Google Play Core, ML Kit, and Impress are stripped out, and the remaining Google libraries are linked as empty stubs.  
- First‑run screens (terms of service and usage‑statistics opt‑in) are skipped, so no usage or crash reports are sent by default.  
- Apart from the above changes, the build uses the same rendering engine and settings as upstream Chromium and is generated automatically a day or two after each stable Google release.  
- The app still connects to Google services by default for component updates, autofill, language translation, and as the default search engine, though the search engine can be changed in Settings.  
- The current F‑Droid version (160.0.8195.60) was added on 23 December 2026, requires Android 10 or newer, and is signed and distributed by F‑Droid.

## Sources

- [Chromium, The open-source web browser Google Chrome is built from, is in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/)
- [Before orbit: turning Kubernetes telemetry into certification evidence](https://me.bertof.net/post/before-orbit-kubernetes-certification-evidence/)
- [Upgrading SSH keys](https://hugovk.dev/blog/2026/upgrading-ssh-keys/)
