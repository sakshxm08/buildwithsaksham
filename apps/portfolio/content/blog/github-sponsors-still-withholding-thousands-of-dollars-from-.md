---
title: "GitHub Sponsors Still Withholding Thousands of Dollars from Open‑Source Developers"
description: "GitHub Sponsors, the platform many of us rely on to monetize open‑source work, is still holding back thousands of dollars that should have been paid out mo"
pubDate: 2026-12-14
category: "Open Source"
readTime: 11
cover: "/blog-covers/github-sponsors-still-withholding-thousands-of-dollars-from-.png"
blocks: {"tldr":["GitHub Sponsors bug leaves at least 13 devs waiting over 120 days for payouts promised within 60 days.","A reported A$5,553 in late or unpaid funds; one case took 131 days to clear a A$750 sponsorship.","Bug forces accounts into permanent manual‑payout mode, requiring manual review to release funds.","Public pressure fixes other bugs quickly, but this payout issue remains unaddressed."],"stats":[{"value":"13","label":"developers affected"},{"value":"A$5,553","label":"total delayed/unpaid amount"},{"value":"131d","label":"longest delay observed"},{"value":"60d","label":"promised payout window"}],"chart":{"title":"Payout delays vs promised window","unit":"days","note":"Comparison of promised payout window and observed delays","items":[{"label":"Promised","value":60},{"label":"120‑day threshold","value":120},{"label":"Longest delay","value":131}]},"flow":{"kind":"timeline","title":"How the payout bug unfolds","steps":[{"label":"Bug triggers","text":"Account is switched to manual‑payout mode after Stripe review flag."},{"label":"Automatic payout blocked","text":"Monthly ~22nd disbursement never fires, funds sit idle."},{"label":"Developer follow‑up","text":"Support tickets opened after 60‑day deadline passes."},{"label":"Manual release","text":"Only after repeated escalation is a manual payout processed, often months later."},{"label":"Resolution","text":"Bug remains unpatched; developers must monitor and repeatedly contact support."}]}}
slides: ["/blog-covers/github-sponsors-still-withholding-thousands-of-dollars-from--slide-1.png","/blog-covers/github-sponsors-still-withholding-thousands-of-dollars-from--slide-2.png"]
---

GitHub Sponsors, the platform many of us rely on to monetize open‑source work, is still holding back thousands of dollars that should have been paid out months ago. A bug first reported in 2025 has left at least 13 developers waiting over 120 days for payouts that the service’s own Terms of Service promise within 60 days, with the author of the report tracking more than A$5,553 in late or unpaid funds — and the problem appears to be ongoing. The issue resurfaced publicly after a separate $1 k fee glitch was only fixed following a wave of bad publicity, highlighting how little proactive triage GitHub seems to do for its own payment system.

In this post we’ll walk through the timeline of the withheld‑funds bug, examine the evidence gathered from public GitHub discussions and support tickets, and outline what developers can do to protect themselves while we wait for GitHub to publish a post‑mortem and fix the root cause. We’ll also discuss the broader implications for open‑source sustainability when a major platform fails to honor its payout guarantees.

## What happened

In July 2025 a developer received an A$750 sponsorship from Tailscale, but the payout never arrived within the 60‑day window that GitHub’s Sponsors Terms of Service explicitly guarantees. After more than three months of silence, the developer opened a support ticket and was told the account had been placed in “manual payouts” pending a review that never completed. The payment finally cleared after 131 days, well beyond the contractual deadline, and only after persistent follow‑up with GitHub support.  

The same malfunction resurfaced in 2026, this time affecting a broader set of contributors. By the end of the year the reporter had identified at least 13 separate cases, amounting to A$5,553 in funds that were either paid extremely late or still unpaid. All of these incidents trace back to a bug that forces affected accounts into a permanent manual‑payout mode, preventing the automated monthly disbursements the platform promises. The pattern suggests the issue is not isolated but systemic, potentially impacting tens of thousands of dollars in sponsorships across the open‑source community.  

GitHub’s response to the problem has been uneven. When a separate bug caused the platform to deduct a $1 k fee from a $1 k donation, the issue was fixed quickly after it attracted negative attention on Hacker News. In contrast, the payout‑withholding bug remains unaddressed despite repeated complaints, direct messages to senior staff, and public discussions on GitHub’s own forum. The lack of a fix and the absence of any post‑mortem or timeline for resolution leave developers waiting for money that, by the service agreement, should already be in their accounts.

## Why it matters

Developers treat GitHub Sponsors as a predictable cash‑flow source that lets them allocate time to maintain libraries, fix bugs, or ship new features. When a payout that should arrive within the 60‑day window is delayed for months—as in the case of a A$750 sponsorship that took 131 days to clear—the financial planning that underpins that work collapses. Without the promised cash, contributors may have to pause development, dip into personal savings, or abandon projects altogether, which directly harms the ecosystems that depend on those tools.

The delays also run afoul of Stripe Connect’s own rules. Stripe requires that platforms disburse funds within a defined holding period—90 days for most countries, with shorter limits for the United States and Thailand. By holding sponsor money well beyond those thresholds, GitHub is not only breaking its own Terms of Service but also violating the contractual obligations it has with Stripe. This legal mismatch exposes GitHub to potential liability and signals that the platform’s payment infrastructure is not being managed according to industry standards.

Repeated inaction erodes confidence in the sponsorship program. When developers see peers publicly documenting withheld amounts—over A$5,500 across at least 13 cases—and observe that even direct outreach to senior staff goes unanswered, the perception shifts from a temporary glitch to a systemic problem. Trust is hard to rebuild, and many contributors are already looking at alternatives such as Open Collective, Patreon, or Ko‑fi, which offer clearer payout guarantees. A migration of talent and funding away from GitHub would diminish the platform’s role as the central hub for open‑source collaboration, ultimately fragmenting the community and reducing the visibility of projects that rely on sponsorships.

## How it works (background)

GitHub Sponsors routes every contribution through Stripe Connect, which means the payout schedule is not set by GitHub alone but also by Stripe’s country‑specific holding periods. Stripe’s terms list a 10‑day hold for Thailand, a two‑year hold for the United States, and a 90‑day hold for all other countries. After the holding period expires, GitHub’s own policy says it should automatically transfer the funds to the developer’s bank account around the 22nd of each month.

When Stripe flags an account for additional review, the integration switches the sponsor’s payout mode to “manual payout.” This state is intended to be temporary: the account stays in manual mode only until the review is completed, after which the automated monthly disbursement should resume. In practice, developers have reported that once an account lands in manual mode, it can remain there indefinitely, with no notification that the status has become permanent.

The problem appears to be a bug that locks accounts in manual‑payout mode. Because the account never reverts to the automatic schedule, the regular ~22 nd‑of‑month payout never triggers. Affected developers have seen their balances sit idle for well beyond the 60‑day window described in GitHub’s Terms of Service, with some cases stretching over 120 days before a manual intervention finally releases the money. The bug effectively overrides both Stripe’s country‑based holding periods and GitHub’s promised monthly disbursement, leaving open‑source maintainers without the income they expected.

## The key details and numbers

One of the most concrete examples is a developer who waited 131 days for a payout that should have arrived within GitHub’s 60‑day window. The delayed amount was A$750, meaning the payment was 71 days late—well beyond the terms of service that promise a two‑month turnaround. The same developer notes that the delay only ended after a series of follow‑ups with GitHub support, which eventually flagged the account for “manual payouts” and required a manual review before releasing the funds.

The problem is not isolated. At least 13 developers have publicly reported similar delays, and together they account for more than A$5,553 in payments that were either paid very late or remain unpaid. These figures come from a crowdsourced tally of complaints posted on GitHub’s community discussions, showing that the issue affects a noticeable slice of the open‑source sponsor base rather than a handful of outliers.

GitHub’s own internal discussion thread (e.g., discussion #180328) provides a rare glimpse into the mechanics behind the hold‑ups. In the ticket, a support representative confirmed that the affected accounts were stuck in a “manual payout” mode pending a review for program integrity. The response also indicated that the fix was applied only after the reporter escalated the case multiple times, suggesting that the automated payout path was not re‑enabled automatically.

Taken together, these data points illustrate a pattern: payments that should be processed within two months are sometimes delayed by months, affecting dozens of developers and amounting to thousands of dollars. The manual‑payout flag and the need for repeated follow‑ups highlight a systemic gap in GitHub Sponsors’ payout workflow that still needs a robust, automated solution.

## What it means for developers

Developers who rely on GitHub Sponsors now have to treat the payout dashboard as a live monitoring tool rather than a set‑and‑forget page. The bug described by Tadhg Lewis shows that funds can sit in “manual payout” mode for well beyond the 60‑day window promised in the Terms of Service, sometimes stretching to 131 days before a payment finally arrives. In practice this means opening a support ticket as soon as the expected payout date passes and checking the ticket regularly; the longer you wait, the more likely the delay will grow. If the ticket goes unanswered for weeks, escalating to a new ticket or reaching out on Twitter can keep the issue from disappearing into the backlog.

What’s striking about the reports is that public pressure appears to be the only catalyst for a timely fix. Lewis notes that after posting the problem on Hacker News, GitHub staff intervened and corrected a separate $1 k fee bug that had gone unnoticed for two years. Similar public threads on the GitHub Community Discussions (e.g., #180328, #187512) have also prompted manual reviews and eventual payouts. While this isn’t a formal escalation path, it suggests that developers may need to share their experiences on forums or social media to get a response, effectively turning community visibility into a de‑facto support channel.

Given the uncertainty, it’s prudent to diversify income streams rather than banking on a single platform. Open‑source maintainers can explore alternatives such as Patreon, OpenCollective, or Ko‑fi, which have different payout schedules and may be less prone to the manual‑review bottleneck observed on GitHub. Even a modest secondary channel can smooth cash flow and reduce the stress of waiting weeks for a sponsor’s contribution.

Finally, keep an eye on any updates to GitHub’s payout policies and the underlying Stripe Connect requirements, which mandate that funds be released within a specific holding period (90 days for most countries). If the platform’s behavior consistently violates those terms, documenting the breach and referencing the official Stripe policy can strengthen your case when you raise a support ticket or consider moving to another service.

## Limits and caveats

The numbers we have are almost certainly a floor, not a ceiling. The A$5,553 that the original reporter tallied comes from 13 publicly identified developers who posted about the bug; the author explicitly notes that the “low end” suggests “tens of thousands” could be affected if we include people who never spoke up. Because GitHub does not publish a consolidated list of delayed payouts, any developer who chose not to raise a support ticket or who simply accepted the delay as a loss is invisible to us, meaning the true scale is likely larger than the publicly visible sample.

GitHub has not released an official post‑mortem, nor have they quantified the total amount of money held up by the bug. The only public statements are scattered replies in support tickets and a handful of social‑media mentions. Without a formal analysis from the platform, we cannot verify how many accounts were stuck in manual‑payout mode, how long each delay lasted, or whether the issue has been fully eradicated across all regions and currencies.

What we can see from the timeline is that the bug only moved forward after external pressure—first a 131‑day delay that was resolved after repeated tickets, then a broader outcry on Hacker News that prompted a rapid fix for a separate fee‑deduction problem. This pattern suggests that internal processes alone have not triggered a systemic change; instead, visibility and public scrutiny appear to be the primary catalysts for remediation. As a result, there is no guarantee that a similar payout‑stuck scenario won’t reappear if the underlying manual‑review logic remains unchanged.

In practice, developers should treat GitHub Sponsors payouts as a best‑effort service rather than a guaranteed cash flow. Monitoring payout status, keeping records of expected dates, and having a fallback plan (e.g., alternative funding channels) can mitigate the risk of another prolonged hold‑up, especially given the lack of a formal, proactive fix from GitHub.

## Key takeaways

- GitHub Sponsors’ Terms of Service require payouts within 60 days of the first sponsorship, but developers have reported waiting up to 131 days for funds.  
- A bug that places accounts in “manual payout” mode can cause sponsorship money to be delayed indefinitely unless the developer repeatedly contacts support.  
- In 2025 the author had A$750 withheld for 131 days, and they have identified at least 13 other developers affected, totaling over A$5,553 in late or unpaid funds.  
- GitHub’s payout schedule sometimes shows a 90‑day holding period, which exceeds both their own 60‑day policy and Stripe Connect’s maximum of 90 days, constituting a potential terms‑of‑service violation.  
- The issue appears to be resolved only after public pressure; staff responded and fixed a separate $1 k fee bug only after it was highlighted on Hacker News.  
- The author’s outreach to senior GitHub staff (COO and others) was ignored, indicating that escalation through internal channels may not be effective without external visibility.

## Sources

- [GitHub Sponsors is still not paying thousands of dollars to open source devs](https://tadhglewis.dev/github-sponsors-not-paid/)
- [Gemini Agent](https://gemini.google/overview/agent/)
- [MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more](https://www.openwall.com/lists/oss-security/2026/12/12/5)
