---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 88 items, 16 important content pieces were selected

---

**Technology News**
1. [Anthropic Paper Presents Quasi-Polynomial Quantum Lattice Algorithms](#item-tech-news-1) ⭐️ 8.0/10
2. [Homomorphic-Encrypted Llama 3.1 8B Runs at 1.7 Tokens per Second](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 发布四篇格密码论文，称新算法对 ML-KEM 和 ML-DSA 无实际威胁](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare Releases Open-Weight Clairic Extraction Models](#item-tech-news-4) ⭐️ 7.0/10
5. [Dario Amodei Essay Argues for Pacing Frontier AI Development](#item-tech-news-5) ⭐️ 7.0/10
6. [USB2shell Exploit Gains Linux Root via SCSI Driver, Fixed in 7.2.8](#item-tech-news-6) ⭐️ 7.0/10
7. [Commentary: LLM-Assisted Writing Weakens Paper Authorship as a Signal](#item-tech-news-7) ⭐️ 7.0/10
8. [Cloudflare Says Post-Quantum Cryptography Remains Safe](#item-tech-news-8) ⭐️ 7.0/10
9. [Essay Argues C++ Is Falling Behind on Tooling and Packaging](#item-tech-news-9) ⭐️ 7.0/10
10. [Google and Molecule.one Report AI-Discovered Chemical Reaction](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic Reportedly Delays Next Model Pretraining by Six Weeks](#item-tech-news-11) ⭐️ 7.0/10
12. [Hackers exploit critical WP Rocket flaw for PHP code execution](#item-tech-news-12) ⭐️ 7.0/10
13. [React2Keys AI Campaign Reportedly Steals 50,000+ Credentials](#item-tech-news-13) ⭐️ 7.0/10
14. [Cursor Rebrands as Grok Build After From-Scratch Rewrite](#item-tech-news-14) ⭐️ 7.0/10
15. [Nvidia Expands Export-Control Compliance, Requiring Non-US Neoclouds to Verify GPUs](#item-tech-news-15) ⭐️ 7.0/10
16. [OpenAI Proposes Adjustable Capability Ceilings for Superintelligence](#item-tech-news-16) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic Paper Presents Quasi-Polynomial Quantum Lattice Algorithms](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

A paper posted in Anthropic&\#x27;s formal-math GitHub repository presents quasi-polynomial quantum algorithms for integral and module lattices, accompanied by Lean 4 formalizations. The paper itself states that the algorithms are &quot;galactic&quot;: their running-time bounds are asymptotic, and they are not practical for the parameter sets used by ML-KEM and ML-DSA. The repository is not a peer-reviewed venue, and the item provides no independent verification of the results.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** The paper sits in Anthropic&\#x27;s \`formal-math\` repository, which hosts machine-checked Lean 4 formalizations, each subdirectory a self-contained Lake project with its own toolchain pin and build instructions \(tool-2-2\). The \`lattices\` directory contains four papers on lattices, including one quantum program that solves search Module-LWE in quasi-polynomial time for every fixed rank, all large degrees, moduli above a polynomial bound, and almost all square matrices \(tool-2-1\). Module-LWE is the underlying hardness assumption for ML-KEM and ML-DSA, so the result&\#x27;s scope bears directly on lattice-based cryptography even though the algorithms are described as galactic and impractical for those parameter sets.

**「Impact」** Because the paper explicitly excludes ML-KEM and ML-DSA parameter sets, the result does not by itself change the security assumptions behind those deployed schemes; its significance for current cryptographic practice depends on follow-up work and review that the supplied material does not provide.

**「Community Discussion」** Commenters highlighted the scale of the artifact, with one comparing it to a 2015 RNN demo that produced LaTeX that &quot;almost compiles&quot; and noting that a model now produced a 283-page proof of a significant quantum-algorithms result. Another commenter linked the other lattice papers in the same release, and a third quoted the paper&\#x27;s own caveat that the algorithms are galactic and impractical for ML-KEM and ML-DSA.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/formal-math/tree/main/lattices">formal-math/lattices at main · anthropics/formal-math · GitHub</a></li>
<li><a href="https://github.com/anthropics/formal-math">GitHub - anthropics/formal-math</a></li>

</ul>
</details>

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#formal verification`, `#Lean 4`, `#research`

---

<a id="item-tech-news-2"></a>
### [Homomorphic-Encrypted Llama 3.1 8B Runs at 1.7 Tokens per Second](https://bel.belfortlabs.com/) ⭐️ 8.0/10

A demonstration runs inference on Llama 3.1 8B under homomorphic encryption at a stated 1.7 tokens per second, according to the linked project page and Hacker News discussion. The item is a demo/paper link with limited technical detail in the supplied material, so the throughput figure is a vendor-stated result rather than an independently measured one. The demonstration covers a dense 8B open model; no claims are made about larger or mixture-of-experts models.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**「Background」** Belfort Labs released Bel-0 on November 30, 2026, as a research preview that runs Meta&\#x27;s Llama 3.1 8B Instruct entirely under fully homomorphic encryption, so the host never sees plaintext prompts, activations, or answers. The company published latency, accuracy, and cost figures alongside the demo, including a reported 4.8 seconds to first token. The demonstration is a research preview rather than a production service, and the supplied sources do not establish prior FHE inference of a full 8B-parameter LLM at this scale.

**「Practical implications」** For privacy-focused deployments, the demo suggests fully encrypted inference is feasible on a widely used open model, but at 1.7 tokens per second it remains far slower than typical plaintext serving. Commenters note that confidential computing offers comparable confidentiality with better performance when providers supply a solid attestation trail, so the choice between FHE and trusted-execution approaches depends on whether the threat model requires the provider to never see plaintext.

**「Community debate」** Commenters raised concrete limitations: jbirnick noted the model provider still learns each message&\#x27;s length, which a malicious provider could exploit, and devttyeu questioned whether FHE can scale efficiently to larger mixture-of-experts models while arguing confidential computing offers reasonably comparable confidentiality given good attestation. zshcoder said they expected better performance but welcomed the progress and expect local or self-hosted models to be the easier option to emerge first.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026">Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...</a></li>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://www.prnewswire.com/news-releases/belfort-launches-the-first-encrypted-llm-to-enable-companies-to-use-ai-without-decrypting-their-data-302951839.html">Belfort launches the first encrypted LLM to enable companies ...</a></li>

</ul>
</details>

**Tags**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#confidential computing`, `#open models`

---

<a id="item-tech-news-3"></a>
### [Anthropic 发布四篇格密码论文，称新算法对 ML-KEM 和 ML-DSA 无实际威胁](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic 发布了四篇格密码理论论文，其中一篇提出一种量子算法，在渐近意义上能更快求解后量子标准 ML-KEM 和 ML-DSA 所依赖的部分数学问题。Anthropic 表示，该算法只在密钥规模远超实际使用场景时才成立，在现实密钥长度下仍比现有方法慢得多，因此对当今安全系统没有实际影响。该公司称，这些结果降低了它对结构化格的长期信心，而另外三篇论文则提高了对非结构化格的信心。Anthropic 还表示，这些结果是借助一个未发布的 Claude 模型发现的，草稿此前已交由外部密码学家和美国政府审阅。

telegram · zaihuapd · Nov 30, 23:32

**「Background」** ML-KEM and ML-DSA are NIST post-quantum standards built on structured lattices, and their security rests on assumptions about how hard those lattice problems are to solve, including by quantum algorithms. Anthropic&\#x27;s four papers arrived shortly after rumors circulated that RSA-2048 had been broken; coverage notes that RSA was untouched and that the lattice results were published as the RSA rumor peaked.

**「影响」** Anthropic 建议继续向后量子密码迁移，采用混合方案和可快速切换的系统，而不是因为这项结果就放弃 ML-KEM 或 ML-DSA。对于部署后量子标准的组织而言，实际可操作的结论是：这些标准目前仍被视为最强公钥算法之列，但结构化格假设的长期稳健性现在需要更密切地关注。

**「社区讨论」** Hacker News 的评论者大多将该结果描述为一种“银河算法”：它只对假设中规模大得多的密钥版本有效，而且目前不存在密码学相关量子计算机。一位评论者指出，被打破的并不是 NIST 的安全目标，而是关于结构化模块格抵抗渐近量子捷径的假设；另一位评论者则引用了 Anthropic 的说法，即经典攻击没有改善，非结构化格的理论基础反而得到加强。

<details><summary>References</summary>
<ul>
<li><a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html">Anthropic Lattice Papers: Quantum Attack on ML-KEM Math</a></li>
<li><a href="https://paddo.dev/blog/it-was-lattices">It Was Lattices: What Anthropic&#x27;s ML-KEM and ML-DSA Papers ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum algorithms`, `#AI for research`, `#security standards`

---

<a id="item-tech-news-4"></a>
### [Cloudflare Releases Open-Weight Clairic Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has published open-weight versions of its Clairic document extraction models under the Apache license, according to community discussion of the release. Commenters report that the models now perform comparably to Scaledown, the competitor Cloudflare benchmarked against, though users note the flash and full tiers cost roughly 2x and 5x more respectively. A commenter also flags a functional gap: Clairic does not appear to support extracting an unknown-length list of objects, such as all line items on a receipt. The source provides no independent benchmark data or official specification, so accuracy and pricing claims rest on user reports.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Cloudflare first announced Clairic as a preview extraction model on Workers AI under the identifier @cf/cloudflare/clairic, and at that stage said it intended to release open weights without giving a date, so self-hosting was not possible. The open-weight release now makes the models available beyond the hosted preview, with Clairic and Clairic-flash offered on Workers AI as @cf/cloudflare/clairic and @cf/cloudflare/clairic-flash.

**「Impact」** Developers evaluating Clairic for extraction workloads face a trade-off: community testers report accuracy now comparable to Scaledown&\#x27;s tool, but note Clairic&\#x27;s flash and full tiers cost roughly 2x and 5x more, respectively. Teams whose tasks require extracting an unknown number of list items should verify support before adopting, since one commenter says Clairic appears unable to do so. Cloudflare&\#x27;s own comparison shows Clairic-preview returning null for a merchant name that Clairic extracted correctly, and the company describes promotional pricing as limited-time.

**「Community Discussion」** One commenter who had tested the earlier Clairic preview said it was meaningfully worse than Scaledown but now finds the two comparable, while citing higher cost and slow, inconsistent support from Scaledown as tradeoffs. Another user praised the Apache license but questioned pricing at more than double Jev, and a third asked for smaller Qwen or MoE Qwen backbones to make local deployment easier.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic -flash are now open - weight , from the...</a></li>
<li><a href="https://www.sanity.io/glossary/clairic-cloudflare-model">What is Clairic ? Cloudflare &#x27;s extraction model explained | Sanity</a></li>
<li><a href="https://www.stackone.com/blog/cloudflare-clairic-extraction-model/">What Is Cloudflare Clairic ? System One Extraction ... | StackOne</a></li>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic -flash are now... | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#document-extraction`, `#open-weights`, `#OCR`, `#machine-learning`, `#cloudflare`

---

<a id="item-tech-news-5"></a>
### [Dario Amodei Essay Argues for Pacing Frontier AI Development](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei published a second essay, &quot;We Must Pace the Frontier, Part 2,&quot; arguing that frontier AI development should be deliberately paced. The item as supplied is largely a link to the essay plus a Hacker News thread with over 1,000 comments; the essay&\#x27;s specific proposals, conditions, and any commitments are not included in the available content, so the concrete details of what Amodei proposes cannot be verified here. The discussion centers on existential risk, competitive pressure, and who actually controls the pace of frontier model releases.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** The essay is a follow-up to Amodei&\#x27;s earlier &quot;We Must Pace the Frontier,&quot; which proposed a three-step plan for building AI at a balanced rate that aims to ensure safety while still achieving its benefits. The new post moves from that general framework to an early outline of possible frontier AI legislation built on five principles, including risk assessment requirements, testing and auditing, embedded evaluators, speed limits to prevent full recursive self-improvement, and pacing the frontier.

**「Impact」** Because the supplied material does not include the essay&\#x27;s specific proposals, it is not possible to state a concrete operational consequence for labs, developers, or policymakers. The debate suggests the practical question is whether any pacing proposal would bind actors outside the largest labs, with commenters arguing that non-US competitors have little incentive to slow down.

**「Community Discussion」** Commenters were skeptical that a voluntary pause would hold: kylecazar noted that past pause announcements were followed shortly by new model releases, and tensor argued that anyone not already at the level of Anthropic or OpenAI has little reason to agree. CoolestBeans disputed the premise that a single lab sets the pace, asking who released the recent models and controls the constraining data, compute, and capital, while santiago-pl described adding a slowdown feature to an internal AI gateway to discourage use of more expensive models.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">We Must Pace the Frontier, Part 2 - Dario Amodei</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI safety`, `#frontier models`, `#industry analysis`, `#open source competition`

---

<a id="item-tech-news-6"></a>
### [USB2shell Exploit Gains Linux Root via SCSI Driver, Fixed in 7.2.8](https://usb2shell.com/) ⭐️ 7.0/10

usb2shell is a physical-access exploit that gains root on Linux by plugging in a crafted USB device, abusing the kernel&\#x27;s SCSI driver rather than impersonating a keyboard or mouse. Commenters report the flaw was fixed in kernel 7.2.8, cut on 25 September, and that maintained distributions updated more often than every couple of months likely already carry the fix. The exploit reportedly works even when the machine is locked or booted with no one logged in, though it requires brief physical access to the device.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** The exploit is tracked as CVE-2026-98232 and was reported to the linux-scsi mailing list by the automated code reviewer Sashiko AI Review, with Drivesec independently finding the bug, writing a fix, and building the exploit chain, according to tproger.ru. Community commenters say the fix landed in Linux 7.2.8, which rpdillon dates to 25 September 2026, so maintained distributions that update regularly likely already carry the patch.

**「Impact」** Because the attack needs only a minute or two of physical access and leaves the system apparently untouched, users should confirm their kernel is at 7.2.8 or later; commenters note 7.2.15 shipped on 1 November, so regularly updated systems are likely already patched.

**「Community Discussion」** Commenters pushed back on dismissing the attack as a routine rubber-duck-style input spoof, with jcul stressing it is a genuine SCSI driver exploit that works on locked or logged-out machines. negura cited QubesOS&\#x27;s model of attaching USB devices to a disposable unprivileged VM as limiting the blast radius, while hxorr questioned whether Linux filesystems are hardened against malicious on-disk structures that could be automounted from a found USB drive.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://tproger.ru/news/usb2shell-usb-ustrojstvo-vypolnilo-komandu-ot-root-na-yadre-debi">USB 2 Shell : USB-устройство выполнило команду от root на ядре...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security`, `#exploit`, `#usb`, `#vulnerability`

---

<a id="item-tech-news-7"></a>
### [Commentary: LLM-Assisted Writing Weakens Paper Authorship as a Signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

A commentary post argues that LLM-assisted writing has eroded paper authorship as a reliable signal of competence, and the accompanying Hacker News discussion adds practitioner observations. A commenter who says they have reviewed CS papers for about 10 years and are on two top-conference program committees reports that, across roughly 30 submissions read this year, typos and grammar mistakes have nearly vanished while many submissions have become essentially incomprehensible. An industry commenter says design documents that once marked the shift to senior engineer can now be generated with minimal effort and fall apart under scrutiny. These are individual accounts, not measured findings.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Why it matters」** Peer review and engineering promotion have long treated clear, well-argued writing as evidence of understanding, so a drop in the cost of producing polished text changes what those artifacts can demonstrate. The discussion reflects that shift rather than reporting a specific tool, version, or study.

**「Practical consequence」** The commenters describe adjusting how they evaluate work: the industry commenter says they now look at how engineers respond when a document is questioned rather than at the document&\#x27;s polish alone, and the reviewer reports that cleaner surface text no longer distinguishes submissions. Readers evaluating papers or design docs may need to probe the underlying reasoning directly.

**「Discussion」** Commenters disagree about the right response. A PhD candidate argues paper quality has always been relative and that the proper response is to produce higher-quality work rather than more papers of the same quality, while another commenter says writing is itself a way to learn and that &quot;wrote the book on X&quot; reflects real expertise. A separate thread questions whether academics should focus on solving actual problems, with a reply arguing they should further understanding of the world, which sometimes includes such problems.

**Tags**: `#AI-assisted writing`, `#academic publishing`, `#peer review`, `#software engineering culture`, `#LLMs`

---

<a id="item-tech-news-8"></a>
### [Cloudflare Says Post-Quantum Cryptography Remains Safe](https://blog.cloudflare.com/pq-is-still-safe/) ⭐️ 7.0/10

Cloudflare published a blog post arguing that post-quantum cryptography, specifically ML-KEM and ML-DSA, remains safe despite recent cryptanalytic results, including work attributed to Anthropic. The post states that Anthropic&\#x27;s results do not indicate a fundamental flaw in either scheme. The item is a vendor commentary rather than a primary research result, and no source text was supplied, so the specific cryptanalytic findings and any measured security margins are not available here.

hackernews · soheilpro · Dec 1, 01:34 · [Discussion](https://news.ycombinator.com/item?id=50709585)

**「Background」** The post responds to recent cryptanalytic results attributed to Anthropic, which outside reviewers described as a theoretical attack on the math behind ML-KEM and ML-DSA rather than a practical break; one assessment said even 2^1000 quantum operations would fall far short of what the method needs against ML-KEM-512 and ML-DSA-44, the lowest standardized security levels. Both algorithms are among the post-quantum schemes NIST recommends as industries migrate in anticipation of quantum computers.

**「Impact」** The post is aimed at organizations weighing a migration to ML-KEM and ML-DSA, but it does not address whether ML-KEM remains the right migration target given possible future cryptanalytic techniques that build on these results. Readers should treat the reassurance as a vendor argument rather than an independent assessment until the underlying cryptanalysis is reviewed.

**「Community Discussion」** Commenters questioned the reassurance: roywiggins asked whether the existence of a quasipolynomial solver, even if impractical, is itself a fundamental flaw, and ameliaquining said the post dodges whether ML-KEM is still the right migration target. tptacek noted that co-authors Bas Westerbaan and JP Aumasson are well-known academic cryptographers, while arisAlexis was skeptical of the &quot;for now&quot; framing.

<details><summary>References</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/11/30/anthropic-post-quantum-encryption-01185734">Anthropic sends ‘warning shot’ of cracks in advanced ...</a></li>
<li><a href="https://www.techspot.com/news/114764-anthropic-ai-found-crack-encryption-meant-survive-quantum.html">Anthropic says AI found a crack in the encryption meant to ...</a></li>
<li><a href="https://cybersecuritynews.com/claude-post-quantum-cryptography-attack/">Anthropic&#x27;s Claude Discovers Theoretical Attack on NIST Post ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#ML-KEM`, `#security`, `#cryptanalysis`, `#Cloudflare`

---

<a id="item-tech-news-9"></a>
### [Essay Argues C++ Is Falling Behind on Tooling and Packaging](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast) ⭐️ 7.0/10

An essay by Vinnie Falco argues that C++ is falling behind on tooling, packaging, and standardization, and Hacker News commenters largely agreed with its diagnosis. The piece is an opinion argument rather than a report of a shipped change or measured result, and no source text was supplied, so its specific claims cannot be verified here. Commenters described concrete build and dependency problems, including CMake and Abseil version-detection failures and the difficulty of linking against binary-only libraries.

hackernews · simonask · Dec 1, 08:18 · [Discussion](https://news.ycombinator.com/item?id=50712143)

**「Background」** C++ has long lacked a standard package manager and unified build tooling, leaving dependency management to third-party tools such as CMake and Conan rather than a language-level system comparable to Rust&\#x27;s Cargo. The essay&\#x27;s argument builds on this long-standing gap, which commenters describe as a deliberate choice by the standardization committee to avoid controversy.

**「Community Discussion」** One commenter reported spending five years fighting C++ in a finance setting, where a 20-minute task became hours of CMake work because a deep Abseil dependency segfaulted on std::string\_view version detection, and binary-only libraries added days of work. Another argued that C shares most of the same problems, with no universal package manager and no strong standard library, and that APIs and behaviors rather than libraries should be standardized. A third predicted C++ will decline as AI makes writing Rust and rewriting C++ easier, while another said the committee long avoided packaging to dodge controversy and questioned whether a Cargo-like dependency manager would have reduced the need for many std:: additions.

**Tags**: `#C++`, `#programming languages`, `#build systems`, `#package management`, `#language standardization`

---

<a id="item-tech-news-10"></a>
### [Google and Molecule.one Report AI-Discovered Chemical Reaction](https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/) ⭐️ 7.0/10

Google and Molecule.one reportedly used AI to discover a commercially relevant chemical reaction, according to a brief TechCrunch report. The account frames the result as evidence that automated laboratories could affect fields from drug discovery to materials science. The supplied material does not name the reaction, the AI methods used, or any independent verification, so the claim should be treated as a vendor-reported result rather than a measured outcome.

rss · TechCrunch AI · Nov 30, 17:00

**「Background」** The reported result combines two strands of prior work: Google&\#x27;s Gemini models and Molecule.one&\#x27;s Maria platform for planning and running chemistry experiments. A secondary report describes the setup as Gemini 4 Argon paired with Maria and an autonomous lab, which proposed a chemistry direction, planned and ran experiments, and analyzed results in about a month, with humans still troubleshooting ingredient incompatibilities. Molecule.one&\#x27;s site also describes an earlier collaboration with OpenAI using Maria for a near-autonomous organic-chemistry discovery, indicating this is a continuing line of work rather than an isolated demonstration.

<details><summary>References</summary>
<ul>
<li><a href="https://letsdatascience.com/news/google-and-moleculeone-use-ai-led-lab-to-discover-reaction-43395e7b">Google and Molecule.one Use AI-Led Lab to Discover Reaction</a></li>
<li><a href="https://molecule.one/">molecule.one - Chemistry AI for Autonomous Discovery</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#chemistry`, `#automated laboratories`, `#drug discovery`, `#materials science`

---

<a id="item-tech-news-11"></a>
### [Anthropic Reportedly Delays Next Model Pretraining by Six Weeks](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) ⭐️ 7.0/10

Anthropic has reportedly delayed pretraining of its next model by six weeks, according to TechCrunch. The report pairs the delay with CEO Dario Amodei&\#x27;s push for laws intended to slow development at the AI frontier, while critics dispute the company&\#x27;s stated motives, pointing to its lobbying and a leaked draft bill. The supplied account names no model or version, gives no technical detail on the delay, and provides no specifics on the draft bill, so the claims remain unverified within the available evidence.

rss · TechCrunch AI · Nov 30, 15:59

**「Background」** Anthropic&\#x27;s delay is framed by the company as an effort to &quot;pace the frontier&quot; and meet &quot;desired safety and security goals,&quot; with CEO Dario Amodei also announcing a 14-day self-improvement wait and a five-part AI law plan, according to CNBC and CASRAI coverage of the same announcement. The supplied source does not name the affected model or version, so the specific capability at stake remains unspecified.

**「Impact」** Because the report identifies no model, timeline, or bill text, readers tracking frontier releases cannot yet assess whether the six-week delay changes any published schedule or availability commitment. The dispute over Anthropic&\#x27;s motives also means the delay should be treated as a reported development rather than a confirmed policy shift until the company or the draft bill&\#x27;s contents are documented.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-delays-next-frontier-model-pretraining-six-weeks-safety-2026">Anthropic Delays Next AI Model 6 Weeks for Safety — CASRAI</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html">Anthropic delays next AI model pretraining until January ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#frontier models`, `#Anthropic`, `#AI regulation`, `#industry news`

---

<a id="item-tech-news-12"></a>
### [Hackers exploit critical WP Rocket flaw for PHP code execution](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/) ⭐️ 7.0/10

Hackers are actively exploiting a critical vulnerability, tracked as CVE-2026-125812, in the WP Rocket caching plugin for WordPress that allows arbitrary PHP code execution on affected sites. The report confirms real-world exploitation but provides no details on the vulnerable versions, the attack mechanism, or available mitigations. Site operators running WP Rocket should treat the plugin as potentially compromised until vendor guidance or a patch is confirmed.

rss · BleepingComputer · Nov 30, 16:20

**「Background」** WP Rocket is a widely used caching and performance plugin for WordPress, so a code-execution flaw in it affects any site running an unpatched copy. A Russian-language report on the same campaign says Patchstack blocked more than 25,000 malicious requests from several attackers, while noting that this counts attempts rather than confirmed compromises. The supplied source does not specify the vulnerable versions, the exploitation mechanism, or a fixed release.

**「Impact」** Because the flaw permits arbitrary PHP code execution, a successful exploit can give an attacker control over the affected WordPress site&\#x27;s server-side code, not just its caching behavior. Site operators running WP Rocket should treat this as urgent and check for a patched plugin version or vendor guidance before assuming their installation is safe; the supplied source does not specify affected versions or a fixed release.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/a/aw3JSyaAsBK9RlEl">Плагин WP Rocket атакуют через уязвимость в версиях до... | Дзен</a></li>

</ul>
</details>

**Tags**: `#security`, `#wordpress`, `#vulnerability`, `#web-security`, `#cve`

---

<a id="item-tech-news-13"></a>
### [React2Keys AI Campaign Reportedly Steals 50,000+ Credentials](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/) ⭐️ 7.0/10

An automated, AI-powered credential theft campaign dubbed &quot;React2Keys&quot; has reportedly stolen more than 50,000 credentials from 19,000 hosts across 400 organizations, according to BleepingComputer. The supplied excerpt provides only these aggregate figures and does not describe the attack mechanism, the affected sectors, or how the campaign was identified. The figures are attributed to the report rather than to an independently measured result, and no remediation guidance or timeline is included in the available material.

rss · BleepingComputer · Nov 30, 12:39

**「Background」** React2Keys is described as an automated, AI-driven credential theft campaign, a category that has grown alongside attacks targeting developer infrastructure. Earlier reporting covered a campaign aimed at 60,000 GitHub repositories that searched for GitHub tokens, repository secrets, cloud credentials, and AI service keys, and also read GitHub Actions runner process memory to expand access and establish persistence in AWS and Azure \(tool-1-1\). A separate supply-chain attack was reported to have exposed cloud keys, repository tokens, SSH keys, Kubernetes secrets, and AI provider keys tied to more than 2,500 organizations \(tool-1-2\). The supplied excerpt does not detail React2Keys&\#x27; mechanism, so how closely it resembles these earlier campaigns is not established.

<details><summary>References</summary>
<ul>
<li><a href="https://www.securityweek.com/attacker-targets-60000-github-repositories-in-credential-theft-campaign/">Attacker Targets 60,000 GitHub Repositories in Credential Theft ...</a></li>
<li><a href="https://arstechnica.com/security/2026/08/terabytes-of-credentials-leaked-in-massive-supply-chain-attack/">Terabytes of credentials leaked in massive... - Ars Technica</a></li>

</ul>
</details>

**Tags**: `#security`, `#credential-theft`, `#ai-powered-attacks`, `#cybersecurity`, `#incident-report`

---

<a id="item-tech-news-14"></a>
### [Cursor Rebrands as Grok Build After From-Scratch Rewrite](https://x.com/build/status/2127470300136964424) ⭐️ 7.0/10

Cursor was renamed Grok Build on November 30, unifying its branding with the terminal product Grok Build TUI while keeping the Cursor logo. The company says the product was rewritten from scratch, with claimed 3–10x speedups and lower memory use; the terminal version now uses Cursor&\#x27;s agent framework and supports third-party models from Anthropic, Google, and others, while the IDE and cloud agents continue as before. The rewritten Agents Window opened for public beta the same day, with wider rollout planned over the coming weeks. From December 7, integrations in apps such as Slack and GitHub must refer to Cursor as Build, though command-line and API automation are unaffected. These performance figures are vendor claims from a brief Telegram summary of a single social post and have not been independently verified.

telegram · zaihuapd · Dec 1, 00:24

**「Background」** The rename follows SpaceXSI&\#x27;s consolidation of its AI coding products under the Grok Build name, with Cursor becoming the Grok Build desktop app. A separate report said OpenAI planned to cut Cursor&\#x27;s model access on November 12 after the SpaceX deal, which bears on the source&\#x27;s note that the rewritten product supports third-party models from Anthropic and Google.

**「What Users Need to Do」** Teams using Cursor through Slack or GitHub integrations should plan to update the name to Build by December 7, while command-line and API automation require no changes. The rewritten Agents Window is initially available only as a public beta, with broader distribution still to come.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/cursor-is-now-grok-build">Cursor is now Grok Build | Grok</a></li>
<li><a href="https://thinkreview.dev/blog/openai-decision-on-cursor-spacex">OpenAI is winding down Cursor . Here&#x27;s what ... | ThinkReview</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#Cursor`, `#Grok`, `#developer tooling`, `#rebranding`

---

<a id="item-tech-news-15"></a>
### [Nvidia Expands Export-Control Compliance, Requiring Non-US Neoclouds to Verify GPUs](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 7.0/10

Nvidia announced an expansion of its national-security and export-control compliance program, requiring non-US neocloud providers to use its Fleet Intelligence tool to verify device identity and location in support of U.S. Bureau of Industry and Security audits. The company said the tool already covers more than 100,000 data-center GPUs, and that it will continue on-site customer checks after shipment. Nvidia is also implementing the Commerce Department&\#x27;s new remote-access rules globally and adding senior roles, including a chief compliance officer and a vice president of global intelligence and national security, with the chief security officer reporting directly to the CEO. The announcement describes a compliance program and vendor requirements rather than an independently verified enforcement outcome.

telegram · zaihuapd · Dec 1, 01:30

**「Background」** Nvidia&\#x27;s Fleet Intelligence device-verification tooling predates this announcement as an internal capability; the change is that non-US neocloud providers are now being required to use it, alongside on-site post-shipment checks. The program also aligns Nvidia with the US Commerce Department&\#x27;s remote-access rules, which the company says it is implementing globally rather than only where legally required.

**「Impact」** Non-US neocloud operators that deploy Nvidia data-center GPUs would need to run Fleet Intelligence device-identity and location verification to stay aligned with the program, and should expect possible post-shipment on-site checks. The new executive roles and direct CEO reporting line for the chief security officer signal that compliance decisions are being centralized at Nvidia.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/nvidia-overhauls-chip-export-control-compliance-fleet-intelligence-congress-2026">Nvidia Overhauls Chip Export Control Compliance — CASRAI</a></li>
<li><a href="https://timewell.jp/en/columns/nvidia-export-control-compliance-fleet-intelligence-2026">Nvidia tightens export compliance: non-US GPU clouds asked to ...</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#nvidia`, `#gpu-infrastructure`, `#cloud-computing`, `#policy`

---

<a id="item-tech-news-16"></a>
### [OpenAI Proposes Adjustable Capability Ceilings for Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI on November 30 proposed that AI developers jointly establish safety standards limiting how far superintelligent systems may exceed human intelligence, with ceilings that can be adjusted as safety techniques mature and human capabilities improve. The company said developers should demonstrate adequate safeguards before crossing each capability threshold. OpenAI suggested combining model perplexity with other evaluations to define those thresholds, and argued that because stronger models are harder to monitor, the first threshold should focus on whether a model can be effectively monitored. The proposal is a policy recommendation rather than a shipped standard or independently verified framework.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** OpenAI&\#x27;s proposal is framed as a starting point for shared AI safety standards intended to keep people in control as AI systems become more capable, according to the company&\#x27;s own post. The item does not cite any earlier OpenAI policy document or prior version of this proposal, so the specific predecessor for the adjustable-ceiling idea is not established in the supplied material.

**「Impact」** If adopted, the proposal would tie permission to develop more capable systems to demonstrated monitoring and safety evidence at each threshold, making evaluation design—such as the perplexity-plus-other-evaluations approach OpenAI suggests—a gating requirement for developers rather than an internal practice. The item does not specify which organizations would set or enforce the ceilings.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#superintelligence`, `#OpenAI`, `#model evaluation`

---