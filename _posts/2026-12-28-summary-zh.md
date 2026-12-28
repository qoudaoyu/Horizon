---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 50 条内容中筛选出 6 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [OpenAI 宣称证明强 BSD 猜想并附 Lean 形式化证明](#item-frontier-ai-1) ⭐️ 8.5/10
2. [Google DeepMind 为 Gemini 推出专用密码分析防护](#item-frontier-ai-2) ⭐️ 7.0/10
3. [Google AI Studio 将支持从 Codex、Claude Code 等编码智能体免费部署](#item-frontier-ai-3) ⭐️ 7.0/10

**科技新闻**
1. [Asahi Linux 7.4 进度报告：触控板与音频底层支持详解](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称 M4 Max 上 Linux 空闲功耗低于 macOS](#item-tech-news-2) ⭐️ 7.0/10
3. [Armin Ronacher 年终回顾：agentic engineering 与开源社区](#item-tech-news-3) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [OpenAI 宣称证明强 BSD 猜想并附 Lean 形式化证明](https://aihot.news/daily/2026-12-28) ⭐️ 8.5/10

OpenAI 于 12 月 25 日在官方 GitHub 数学仓库上传多篇预印本，宣称证明了强 Birch and Swinnerton-Dyer（BSD）猜想以及数域上阿贝尔簇版本的 BSD 猜想，并附带了 Lean 形式化证明文件。这距离其宣称证明弱形式仅 6 天。AIHOT 日报的汇总同时指出，这些内容目前仍是未经同行评审的宣称，且该消息来自第三方日报。

rss · AIHOT 日报 · 12月28日 00:00

**「背景」** OpenAI 的 math 仓库此前已托管由一个未公开内部模型产出的数学手稿与证明工件，用于在开放研究问题上评估模型能力。针对弱 BSD 及相关结果的 Lean 导出曾以 48 项检查全部通过，相关提交为 25d68c071b48，环境为 Lean v4.34.1 与 Mathlib v4.34.1，列出的公理包括 propext、Classical.choice 和 Quot.sound；这为六天后强 BSD 宣称提供了可对照的前序形式化工件。

**「影响」** 对研究者而言，务实做法是先检查仓库中的 Lean 证明工件，而不是把预印本标题直接视为同行评审结论；此前 12 月 19 日关于 BSD 秩部分的 896 页手稿宣称，已在 12 月 20 日合并入仓库，MIT 的 Andrew Sutherland 也公布了验证结果。对使用 OpenAI 模型或 API 的开发者，这意味着评估模型能力时应区分“已形式化、待独立核验”的数学工件与已确认的产品能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/openai-bsd/">Lean exports of OpenAI ’s proofs of weak BSD and related results</a></li>
<li><a href="https://github.com/openai/math/tree/main/">GitHub - openai/math</a></li>
<li><a href="https://math.observer/breakthroughs/openai-bsd-rank-conjecture-claim-2026/">OpenAI releases a claimed proof of the rank part of the Birch ...</a></li>
<li><a href="https://latent.tokyo/en/articles/2026-12-21-openai-bsd-rank-lean">OpenAI claims a proof of the BSD rank conjecture. An MIT ...</a></li>
<li><a href="https://casrai.org/news/openai-birch-swinnerton-dyer-rank-conjecture-claim-2026">OpenAI Claims AI Proof of BSD Rank Conjecture — CASRAI</a></li>

</ul>
</details>

**标签**: `#openai`, `#ai-math`, `#bsd-conjecture`, `#lean`, `#preprint`

---

<a id="item-frontier-ai-2"></a>
### [Google DeepMind 为 Gemini 推出专用密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布更新 Generative AI Prohibited Use Policy，明确禁止利用其模型削弱广泛使用密码学的安全性，并已在最新 Gemini 模型（目前为 Carbon 和 Neon）上开始推出专用密码分析防护，阻止 Gemini 破解广泛使用加密方案、削弱密码学硬度假设，或以影响密码学的方式缩小计算复杂度类之间的差距。该措施是在与美国政府沟通后推出；Google 称会尽量减少对防御性安全、教育和科研的影响：防御者仍可用 Gemini 迁移至后量子密码或使用密码学库，学术界仍可进行密码学教学、算法学习及数学证明辅助。Google 同时承认双用途防护可能产生误拒，表示正持续减少误报，并与 Fairwind Program 等防御者合作。

rss · Google DeepMind Blog · 12月27日 14:50

**「背景」** 此前，NSA、CISA 与 ONCD 于 12 月 2 日发布建议，敦促加速向后量子加密迁移；Google 与其他七家 AI 实验室及互联网公司承诺支持这一转型。此次政策更新延续 Google 对网络攻击和 CBRN 等风险的既有禁止用途限制，将密码分析风险更明确地纳入 Gemini 使用政策与模型护栏。

**「影响」** 对开发者而言，密码学相关提示词将受到更严格审查：后量子迁移、代码审计、密码学库使用和教学性研究仍应可用，但涉及攻击广泛使用方案或削弱硬度假设的请求可能被拒绝；Google 称护栏仅影响极少数特定请求，并会继续减少误报。与此同时，Google 加入 Anthropic 和 OpenAI 的行列，后两者本月早些时候已实施类似限制；Anthropic 也更新了使用政策并推出相关防护。主要模型厂商正在密码分析双用途问题上采取趋同的访问控制，使用多模型流程的开发者需预期跨厂商的同类拒答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/">Anthropic blocks AI-assisted cryptanalysis amid fears of ECC ...</a></li>
<li><a href="https://www.businessinsider.com/google-gemini-cryptography-research-restrictions-anthropic-openai-math-2026-12">Google Restricts Cryptography Prompts in Gemini - Business ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>

</ul>
</details>

**标签**: `#gemini`, `#google-deepmind`, `#ai-safety`, `#cybersecurity`, `#cryptanalysis`

---

<a id="item-frontier-ai-3"></a>
### [Google AI Studio 将支持从 Codex、Claude Code 等编码智能体免费部署](https://x.com/OfficialLoganK/status/2137237622418530322) ⭐️ 7.0/10

Google 的 Logan Kilpatrick 在 X 上宣布，Google AI Studio 即将支持直接从开发者自选的编码智能体部署，点名包括 Antigravity、Codex、Claude Code、Open Code 等，并称该部署“完全免费”。他同时说明该能力目前处于早期访问（early access）测试中，具体上线时间仅以“soon”表示，尚未公布认证方式、额度或平台细节。这属于官方人员的功能预告，而非已全面开放的功能。

twitter · Logan Kilpatrick · 12月27日 17:22

**「背景」** Google AI Studio 目前是 Gemini API 的“从提示词到生产”构建环境，应用的创建与部署环节集中在 AI Studio 自身界面内。此次预告的变化在于把部署入口开放给 AI Studio 之外的主流编码智能体，并明确免除部署费用。

**「影响」** 若落地，使用 Claude Code、Codex 或 Antigravity 的开发者可在既有智能体工作流内完成 Gemini 应用的部署，减少来回切换 AI Studio 控制台的环节；但由于免费部署的认证、配额与限制均未公布，目前更适合作为早期测试观察项，而非据此调整生产流水线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/">Google AI Studio | Build with the Gemini API</a></li>

</ul>
</details>

**标签**: `#gemini`, `#google-ai-studio`, `#coding-agents`, `#claude-code`, `#codex`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进度报告：触控板与音频底层支持详解](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进度报告，介绍其 Apple Silicon Linux 支持的技术进展。报告内容涉及触控板与 Taptic Engine、音频采样率等底层问题，但本条目未提供正文，具体改动与适用范围需以原始报告为准。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个在 Apple Silicon Mac 上运行 Linux 的项目，其进度报告通常记录外设驱动与逆向工程工作。报告称 Taptic Engine 通过触控板所用的同一 HID 接口配置，团队因此为其编写了 HID 驱动；音频方面则修复了 TAS2770 的时钟边沿缺陷——该缺陷会在 96 kHz 采样率下导致 speakersafetyd 崩溃，并启用了更高采样率、改进了触控板掌拒识别。

**「社区讨论」** 多名评论者称赞报告的技术深度，尤其是对 Taptic Engine 波前干涉和音频采样率逆向工程的拆解；一名在 M1 Pro 上使用 NixOS 的用户表示更偏好 Asahi Linux。也有用户表示在 Touch ID 支持前暂不安装，并有人询问 Asahi 与其他 Linux-on-ARM-Mac 项目在硬件覆盖和许可上的对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://zeli.app/story/51072336">Asahi Linux unlocks 96 kHz audio · Hacker News | Zeli</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [报告称 M4 Max 上 Linux 空闲功耗低于 macOS](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

一名开发者发布的博客报告称，在一台 M4 Max Mac 上，Linux 的空闲功耗为 2.56W，而 macOS 为 4.78W，对应约 39 小时与 21 小时的空闲续航，并称静态桌面下 GPU 唤醒为零、后台工作运行在能效核上。帖子标题声称最高可达 2.8 倍电池续航，但作者在评论中给出的空闲数据仅约为 1.9 倍，现有摘录未说明 2.8 倍对应的测试条件。作者注明测试使用低亮度、12 秒采样，因此这是单一博客测量，尚非独立验证或普适结论。对在 Apple Silicon Mac 上运行 Linux 的开发者，该报告提供了一个具体的空闲功耗对比数据点。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 在 Apple Silicon Mac 上运行 Linux 需要针对平台硬件的专门适配；Asahi Linux 项目的文档已为包括 M4 Max 在内的 M4 系列维护功能支持和上游化进度页面。该项目此前的更新也把电池续航和图形支持列为改进重点。

**「实际影响」** 对考虑在 M4 Max MacBook 上使用 Linux 的开发者，这一对比说明空闲功耗是可能带来续航收益的环节；但在低亮度和 12 秒采样的条件下，部署前仍需按实际亮度和典型负载复测，不能直接套用标题中的 2.8 倍数字。

**「社区讨论」** 评论者 kbuck 认为，若这些数据成立，Linux 与 Mac 硬件的组合会成为更强的开发者笔记本方案，同时抱怨 macOS 需要安装多个后台工具来修正设计问题；另有用户询问除低电量模式外延长 M4 续航的办法，并有人分享旧笔记本上 Linux 比 Windows 运行更凉快的经历。上述内容属于个人观点和经验，并非对该测量的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Asahi-Linux-improves-battery-life-and-graphics-features-on-Apple-Silicon-Macs.793258.0.html">Asahi Linux improves battery life and graphics features on ...</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m4/">M4 Series Feature Support (incl. A18 Pro) - Asahi Linux ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#power-management`, `#asahi-linux`, `#benchmarking`

---

<a id="item-tech-news-3"></a>
### [Armin Ronacher 年终回顾：agentic engineering 与开源社区](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 推荐了 Armin Ronacher 的年终文章《Endings and Beginnings》，该文评估 agentic engineering 的现状以及接下来需要推进的方向。Willison 表示自己认同 Ronacher 的担忧：那些选择退出这场讨论的人，恰恰是引导大家走对方向最需要的经验和声音。文章重点关注这一技术转变可能对开源社区造成的冲击，而不仅是工具层面的变化。

rss · Simon Willison · 12月27日 11:54

**「背景」** Ronacher 在文中回顾说，自己这一年“错得很厉害”：他在 1 月时还确信模型能力已经见顶，软件工程所能看到的大部分变化已经发生。这篇年终文章因此也是对他本人年初判断的一次修正。

**「影响」** 按文中说法，这一转变将痛苦地冲击他称为“家”的社区，无论 Python、Rust 还是 JavaScript 都会受到影响。他认为，开源与自由软件运动争取自由许可软件的战斗虽已获胜，但如今环境变成 LLM 在开放信息上训练、先行公司却在身后关门。Ronacher 表示，正因存在道德挑战和可能出现彻底的劳动重组，他希望正在退出这场对话的人也能参与其中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher&#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#AI`, `#open source`, `#software engineering`, `#industry commentary`

---
{% endraw %}
