---
title: "OpenWrt Security Support Policy Update: What Embedded Developers Need to Know"
description: "OpenWrt just announced a shift in its security‑support model that will affect every embedded project still running a stable release. Starting with the upco"
pubDate: 2026-12-10
category: "Security"
readTime: 11
cover: "/blog-covers/openwrt-security-support-policy-update-what-embedded-develop.png"
blocks: {"tldr":["OpenWrt now only supports the current stable series (25.12) and the main branch.","All older releases, including 24.10, are End‑of‑Life and receive no new security fixes.","24.10.9 will be released in ~2 weeks as a final point release with only existing fixes.","25.12.7 is scheduled for next week and will be supported until the next major release (~Feb 2027)."],"stats":[{"value":"Sep 2026","label":"24.10 EOL date"},{"value":"Dec 8 20","label":"Policy announcement date"},{"value":"Feb 2027","label":"Expected next major release"},{"value":"2 weeks","label":"Time until final 24.10.9"}],"chart":null,"flow":{"kind":"timeline","title":"Support transition timeline","steps":[{"label":"Policy announced","text":"8 December 2026 the new security‑support model was announced."},{"label":"24.10 EOL","text":"24.10 entered End‑of‑Life in September 2026, no more security patches."},{"label":"Final 24.10.9","text":"A last 24.10.9 point release will appear in about two weeks with existing fixes only."},{"label":"25.12.7 rollout","text":"The next week a 25.12.7 release will be published and will receive full security support."},{"label":"Next major release","text":"A new major version is expected around February 2027, ending support for 25.12."}]}}
slides: ["/blog-covers/openwrt-security-support-policy-update-what-embedded-develop-slide-1.png","/blog-covers/openwrt-security-support-policy-update-what-embedded-develop-slide-2.png"]
---

OpenWrt just announced a shift in its security‑support model that will affect every embedded project still running a stable release. Starting with the upcoming 25.12 release, the project will only maintain security fixes for the current stable series and the main development branch, dropping the previous “one‑year or six‑months after the next release” guarantee. In practice that means anything older than 25.12—​including 24.10, which went end‑of‑life in September 2026—​will no longer receive patches, and the long‑standing security‑advisories wiki page is being retired in favor of release notes and GitHub advisories.

In this post we’ll break down what the new policy means for your firmware rollout, how to audit the versions you’re currently shipping, and practical steps to stay protected—​whether that’s upgrading to 25.12, moving to the main branch, or planning hardware replacements. We’ll also touch on the broader context of limited volunteer resources and why OpenWrt is looking to a model similar to Debian LTS for longer‑term support.

## What happened

On December 8 2026 the OpenWrt maintainers announced a change to the project’s security‑support policy. In the announcement they explained that the previous model—guaranteeing at least a year of security updates, or six months after the next major release, whichever was later—was being replaced. The new rule ties the support window directly to the release cadence: a stable series will receive security fixes only until the next major version is published.

Because of that shift, only a single stable branch can be maintained at any time. All older releases—including 17.01, 18.06, 19.07, 21.02, 22.03, 23.05, and the recently retired 24.10—are now officially End‑of‑Life and no longer receive patches. The announcement stresses that devices still running those versions should be upgraded promptly, either to the current stable release or to the rolling main branch, to stay protected against known vulnerabilities.

OpenWrt 25.12 has been designated the sole supported stable release under the new policy. It will continue to receive security updates until the next major release appears, which the team expects in February 2027. A forthcoming 25.12.7 point release is slated for the coming week, followed by a final 24.10.9 wrap‑up for the older line, but neither will include new security fixes beyond what is already in the repository.

The policy revision is framed as a response to limited volunteer resources; maintaining multiple older branches was consuming a disproportionate amount of effort. By focusing on a single stable series and the main development branch, the OpenWrt community hopes to provide more reliable, timely security maintenance for the versions that most users will actually run.

## Why it matters

The fact that releases 17.01, 18.06, 19.07, 21.02, 22.03, 23.05 and the now‑EOL 24.10 are riddled with known, unpatched security flaws isn’t just a historical footnote—it directly impacts any device still running those images. Those vulnerabilities can be exploited to gain unauthorized access, inject malicious code, or disrupt network services, and because the project no longer back‑ports fixes, the risk only grows over time. In practice, a router or IoT gateway stuck on one of those versions becomes a low‑effort foothold for an attacker scanning the internet for outdated firmware.

Maintaining security patches across dozens of legacy branches is a heavyweight task that the OpenWrt community simply doesn’t have the capacity to sustain. The announcement makes it clear that a small group of volunteers handles release management in their spare time, and spreading that effort thinly forces trade‑offs: either some releases get delayed updates, or the team has to sacrifice the quality of the current branch. By cutting the support window to “until the next major release,” the project avoids the combinatorial explosion of back‑ports and testing that historically slowed down security response.

The policy shift therefore concentrates limited resources on the active development branch and a single stable series (currently 25.12). With fewer supported lines, the maintainers can more quickly integrate upstream fixes, run regression tests, and publish timely security advisories. For us as embedded developers, that translates into a clearer upgrade path and a higher confidence that the firmware we ship will receive prompt patches for newly discovered bugs.

In short, the change isn’t about forcing upgrades for its own sake; it’s about ensuring that the versions we do support stay genuinely secure. If you’re still on any of the listed EOL releases, the practical takeaway is to plan a migration to 25.12 or the main branch now, rather than hoping a volunteer will eventually back‑port a fix that may never arrive.

## How it works (background)

The original OpenWrt security policy guaranteed that every major release stayed under active maintenance for at least a year, or for six months after the next major version appeared—whichever period was longer. That rule created an overlap where two stable series could receive security patches simultaneously, giving users a safety net while they planned an upgrade. In practice, this meant that a release like 25.12 would continue to get fixes even after 26.01 was out, as long as the six‑month window had not elapsed.

The updated policy removes that overlap entirely. From now on, a stable release is supported only until the next major release is published; once the new version lands, security maintenance for the older series stops immediately. This change narrows the maintenance scope to the current development branch and a single stable series, allowing the volunteer team to concentrate effort on the most recent code base.

Because the support window is shorter, the way fixes are communicated has also shifted. The dedicated “Security Advisories” page on the OpenWrt wiki is being retired, and security patches will be documented in the regular release notes or through GitHub Security Advisories. Not every fix will carry a CVE identifier, so relying solely on CVE tracking is insufficient to gauge a release’s security posture.

The practical impact for embedded developers is clear: you need to upgrade to the newest stable release (currently 25.12) as soon as it becomes available, rather than counting on a lingering support period for an older branch. If your hardware cannot run the latest series, consider moving to the main development branch or replacing the device with one that supports a maintained release.

## Key details and numbers

OpenWrt 24.10 officially entered End‑of‑Life in September 2026, which means the branch will no longer receive any security patches. The policy change announced on 8 December 2026 makes it clear that once a newer stable series is available, the older one is retired, and 24.10 is the first release to be dropped under the new “support until the next major release” rule. Devices still running 24.10 should be considered exposed to any unpatched vulnerabilities that may be discovered after the September cutoff.

To give users a brief window for cleanup, the maintainers plan a final 24.10.9 point release within the next two weeks. This bump will pull in whatever fixes are already present in the repository, but it explicitly will **not** include all known security bugs. In practice, the release is a “warp‑up” rather than a full security back‑port, so relying on 24.10.9 for long‑term protection is unsafe.

The focus now shifts to the currently supported stable series, OpenWrt 25.12. A regular 25.12.7 release is scheduled for the week after the 24.10.9 rollout. Unlike the final 24.10 point release, 25.12.7 will continue the normal security‑maintenance cadence and will receive updates until the next major release, expected around February 2027. This means that any device that can be upgraded to 25.12 will stay within the supported security window.

In short, the timeline is: ‑ 24.10 EOL → final 24.10.9 in ~2 weeks (partial fixes) → 25.12.7 next week (full security support). For embedded developers, the practical takeaway is to plan and test an upgrade to 25.12—or to the main development branch—as soon as possible, because the older 24.10 line will not see further patches.

## What it means for developers

All devices still running OpenWrt 24.10 or any earlier stable release should be moved to the currently supported 25.12 series—or, if you prefer to stay on the cutting edge, to the main development branch. The security policy now only guarantees fixes for the latest stable series and the development tree, so staying on an older branch leaves you exposed to unpatched vulnerabilities that will no longer be back‑ported. In practice, the upgrade path is straightforward: flash the 25.12 image supplied by the project, then apply any pending package updates. If you have a custom image, merge the changes from the 25.12 repository or pull the latest commits from the main branch and rebuild.

When a particular router or IoT board cannot run 25.12 because the hardware is out of the supported device list, the policy explicitly advises replacing the hardware. Continuing to ship a product on an End‑of‑Life release would mean you cannot receive security patches, and any attempt to back‑port fixes would be both time‑consuming and error‑prone. Look for a newer model that is listed as compatible with the 25.12 release; the OpenWrt hardware table is regularly updated and includes a range of low‑cost platforms that meet the same performance and feature requirements.

For organizations that need longer maintenance windows—such as manufacturers rolling out devices with multi‑year lifecycles—the announcement suggests a separate Long‑Term Support (LTS) program, modeled after Debian’s LTS effort. An LTS stream could maintain a frozen snapshot of a stable release, back‑port critical fixes, and provide a predictable security horizon beyond the single‑release support cycle. While OpenWrt does not currently offer such a service, companies can either sponsor a community‑driven LTS effort or contract a third‑party vendor to maintain the required version.

In short, the practical steps are: upgrade every reachable device to 25.12 or the development branch, retire hardware that cannot be upgraded, and consider an LTS strategy if your product roadmap demands extended support. Acting now avoids the security gaps that will inevitably appear once the older releases stop receiving updates.

## Limits and caveats

The new policy makes it clear that a CVE identifier is no longer a reliable proxy for the health of an older OpenWrt release. The announcement notes that “many vulnerabilities discovered internally are fixed without one,” and those patches are recorded only in release notes or GitHub Security Advisories. Because the CVE‑related list on the wiki is being retired, you won’t see a one‑to‑one mapping between every fix and a public CVE. In practice this means you can’t assume a release is safe just because it has no open CVEs – the code may have been hardened behind the scenes.

If you try to keep a legacy version alive by cherry‑picking only the CVE‑linked commits, you’ll be missing a substantial portion of the security work the team does. The policy explicitly warns that “tracking or backporting only CVE‑related fixes is therefore insufficient to keep a release secure.” For embedded projects that need a long support window, the safer path is to move to the currently maintained stable series (25.12 at the time of writing) or to the main development branch, where all security maintenance continues unabated.

The change does **not** affect the main branch at all. The announcement stresses that “OpenWrt will provide security maintenance for the main development branch and only one stable release series at a time,” and that the main branch “continues to receive security maintenance.” So while older stable releases lose the formal support window, the bleeding‑edge code base remains fully covered.

In short, the policy reduces the number of supported releases, removes the public CVE list, and shifts the focus to the main branch and the single current stable series. Relying on CVE tracking alone will leave you exposed, and the only way to stay within the supported security envelope is to upgrade to the latest maintained release or the main development line.

## Key takeaways

- The new OpenWrt security support policy limits maintenance to the current stable release (25.12) and the main development branch, ending support for a release as soon as the next major version is published.  
- OpenWrt 24.10 reached End‑of‑Life in September 2026 and will no longer receive security fixes; users of 24.10 or older should upgrade to 25.12 or the main branch immediately.  
- Only one stable release series is supported at a time, so older releases such as 17.01, 18.06, 19.07, 21.02, 22.03, and 23.05 remain unsupported and contain many unpatched vulnerabilities.  
- Security advisories will no longer be maintained on the OpenWrt wiki; fixes will be documented in release notes or GitHub Security Advisories, and not every fix will have a CVE identifier.  
- The policy change is driven by limited volunteer resources, allowing the project to focus on maintaining current versions rather than back‑porting fixes to older releases.  
- Organizations needing longer support are encouraged to consider an external LTS program similar to Debian’s LTS model.

## Sources

- [OpenWrt: Changes to the Security Support Policy](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html)
- [Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
- [Proofs for free](https://elm-lang.org/news/proofs-for-free)
