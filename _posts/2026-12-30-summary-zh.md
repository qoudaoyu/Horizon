---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 53 条内容中筛选出 12 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [谷歌披露 Gemini 4 Hydrogen 与 Gemini 4 Carbon 测试环境代码遭未授权外泄](#item-frontier-ai-1) ⭐️ 7.0/10
2. [Google 12 月 AI 汇总：Gemini Helium 与 Gemini Titanium 领衔](#item-frontier-ai-2) ⭐️ 7.0/10
3. [Anthropic 关停 Claude Desktop 欺诈防护测试，测试曾扫描用户桌面数据](#item-frontier-ai-3) ⭐️ 7.0/10
4. [Anthropic 用 Claude 筛出 270 个生物猜想，拟出资至多 1 亿美元验证](#item-frontier-ai-4) ⭐️ 7.0/10
5. [OpenAI 展示在 Codex 中用 GPT-6.3 Astra 生成虚拟场景音景](#item-frontier-ai-5) ⭐️ 6.0/10
6. [Google Research 开源 Agile Deliberation 主观图像分类框架](#item-frontier-ai-6) ⭐️ 6.0/10
7. [Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 建模并直接打印](#item-frontier-ai-7) ⭐️ 5.5/10

**科技新闻**
1. [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](#item-tech-news-1) ⭐️ 9.0/10
2. [26 年 glibc 缺陷被指可致本地无密码提权](#item-tech-news-2) ⭐️ 8.0/10
3. [Troomi 儿童设备“军用级安全”宣传遭渗透测试质疑](#item-tech-news-3) ⭐️ 8.0/10
4. [40C3 演讲：隐私是手段，不是目标](#item-tech-news-4) ⭐️ 7.0/10
5. [EWM：在 Emacs 中运行的 Wayland 合成器](#item-tech-news-5) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [谷歌披露 Gemini 4 Hydrogen 与 Gemini 4 Carbon 测试环境代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.0/10

谷歌在其官方博客披露，2026 年 12 月 24 日至 25 日，托管 Gemini 模型的独立云端测试环境遭到网络入侵，攻击者利用涉及员工凭据的漏洞，获取了两个已公开模型 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的代码副本。谷歌表示其安全团队已阻断攻击者对该测试环境的访问，博文随后又称未发现攻击者访问其其他模型的迹象。该披露经《卫报》《纽约时报》等媒体报道后引发广泛关注；部分评论者认为博文措辞模糊，仅能确定“代码”被拿走，无法判断具体是模型权重、推理引擎还是其他文件。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据《卫报》解释，所谓“独立云端测试环境”指用于测试 AI 模型的远程服务器，而非面向用户的生产服务；The Hacker News 亦确认谷歌称攻击者通过员工凭据相关漏洞窃取了 Gemini 4 Hydrogen 与 Carbon 的代码（tool-1-1、tool-1-2、tool-1-3）。谷歌在官方博文中说明事件发生在 12 月 24 日至 25 日，并称安全团队已阻断攻击者对测试环境的访问，但攻击者在被阻断前已拿到上述两个模型的代码副本（tool-1-1）。

**「影响」** 按谷歌披露的口径，事件限于独立云端测试环境且未牵涉用户数据与其他模型，因此使用 Gemini 托管服务的开发者目前没有可见的服务变更；更实用的提示是把“员工凭据 + 独立云端测试环境”列为自有 AI 基础设施审计的必查项，因为这一组合被证明确实足以取走模型相关内容，即使目标只是“已公开”的模型版本。

**「社区讨论」** 评论者 gabriela\_c 认为博文很难读懂：先说拿到两个“广泛可用”AI 模型的“代码”，后面又说未发现访问其他“模型”，据此猜测被取走的可能是推理引擎一类组件；ljoshua 与 giwook 则对谷歌主动公开一起未伤及用户数据的入侵感到意外，并称这与多数公司倾向隐瞒 breach 的做法形成对比。gnfargbl 将话题引向前沿实验室闭源、监管与开放权重模型的争论，另有评论者（throwaway260626）直言认为用互联网数据训练的模型应当免费。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini AI models</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in ...</a></li>

</ul>
</details>

**标签**: `#google`, `#gemini`, `#security`, `#incident`, `#deepmind`

---

<a id="item-frontier-ai-2"></a>
### [Google 12 月 AI 汇总：Gemini Helium 与 Gemini Titanium 领衔](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/) ⭐️ 7.0/10

Google 官方 12 月 AI 月度汇总列出了本月发布的多款模型，其中以 Gemini Helium 和 Gemini Titanium 为核心。Gemini Helium 被描述为在达到与 Gemini Hydrogen 相同顶级智能分数的同时，输出 token 用量减少超过 40%，内部测试中实时编码成本下降 20%–30%，目前正陆续上线 Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini app（通过 Auto 面向所有用户）以及 Search 的 AI Mode（面向 Google AI Pro 和 Ultra 订阅者）。Gemini Titanium 是面向前沿网络安全的模型，官方称在 Chrome 团队 CodeMender agent 的测试中发现 5 倍于同类竞品的已验证漏洞，并在 Wiz 的 Red Agent 实测中用 15 分钟找到一个此前 370 个 agent 小时未发现的未认证访问绕过漏洞，现通过新的 Fairwind Beacon 层级向获批合作伙伴开放。汇总还提到 Nano Banana 3（物体级编辑、图层拆分、透明背景、最高 8K 放大）、Lyria 4 音乐模型（上线 Google Flow Music、Gemini API、AI Studio、YouTube 等）、Gemini Live Duplex 1 全双工音视频模型、Gemini Transcribe Live 1 与 Gemini Transcribe 1（分别覆盖 88 和 93 种语言）、Gemini Decision 2（单步输出校准概率分数，输入 0.10 美元/百万 token、零输出 token 费用）等。

rss · Google AI Blog · 12月29日 15:00

**「背景」** Helium 是建立在 Gemini Hydrogen 之上的一代模型，官方称其延续 Hydrogen 的智能水平但延迟与成本更低；汇总同时提到更早发布的 Gemini 4 Live 与 Live Translate 曾把音频延迟降低超过 3 倍、覆盖 70 多种语言，以及 Gemini Decision 2 在 Artificial Analysis Decision Index 上比前代提升 13 分。由于这是月度回顾文章而非各模型的首次发布公告，具体定价、配额与参数细节仍以各自的发布页面为准。

**「影响」** 对开发者而言，需要注意模型迁移路径：Ars Technica 报道 Helium 最终将取代一个月前发布的 Gemini 4 Hydrogen 覆盖 Google 的各项 AI 产品，因此现在基于 Hydrogen 构建的应用宜开始评估切换；而 Titanium 并非公开发布，除 Google 内部团队外仅通过 Fairwind Beacon 层级向获批合作伙伴开放，一般开发者暂时无法直接调用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/">Gemini Helium is available today, replacing the... - Ars Technica</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**标签**: `#gemini`, `#google`, `#ai-models`, `#cybersecurity`, `#efficiency`

---

<a id="item-frontier-ai-3"></a>
### [Anthropic 关停 Claude Desktop 欺诈防护测试，测试曾扫描用户桌面数据](https://news.google.com/rss/articles/CBMiowFBVV95cUxNY0k1SUFYZ1VfYmFJaTB2bW5oWVYzcUZIRzVFcjdxaTZmYU8tLUluckJpQTl2Z0wzUzZib1RJdFprYWI4bms1UEFQak5UQjk0TEVQa3ZqNnFaM0hVZUUzS1BNMkNDSW84eXFWeEZuODdHbjZLaHM2UExrTVVMZW5ZUXhyV2ROeTFiSndsT2RhdUVpY2paS2Y3NkVPRVN0VDJPcmJr?oc=5) ⭐️ 7.0/10

The Guardian 报道，Anthropic 关闭了 Claude Desktop 中一项“欺诈防护测试”（fraud prevention test），该测试曾扫描部分用户电脑上的数据，公司称今后进行类似测试时会以更透明的方式告知用户。同一轮报道中，The Hacker News 称 Anthropic 已移除 Claude Desktop 中一个隐藏的指纹识别模块，并禁用了 Android 与 iOS 上的类似代码；CNBC 称这是一项数据收集测试在遭遇隐私反弹后被终止。Financial Times 与 Decrypt 的标题将该功能描述为被批评者称为“间谍软件”，Business Insider 报道一名 Anthropic 员工为此道歉，称“那完全不可接受”。以上内容来自各媒体的报道标题与报道正文，Anthropic 未在现有材料中披露该测试的具体技术实现。

google\_news · The Guardian · 12月29日 21:57

**「背景」** 该测试以不易被用户察觉的方式存在于 Claude Desktop 桌面客户端中，CyberSecurityNews 与 Los Angeles Times 的标题称其收集了用户 PC 的硬件与安全相关细节，引起对 AI 客户端本地数据访问边界的讨论。Decrypt 报道后续披露类似代码也出现在移动端（Android 与 iOS），说明问题并非仅限桌面版本。

**「影响」** 具体影响范围有限但值得留意：据 CNBC 报道，该测试覆盖四个个人套餐中不到 10% 的账户，Anthropic 表示除依法必须保留外会删除测试收集的数据；Yahoo Finance 报道公司在博文中宣布结束该测试；Guardian 引述其表态称未来类似测试将更透明地告知用户。对开发者与订阅者而言，这意味着桌面客户端的诊断或风控类代码可能在未明确提示的情况下变更，建议关注 Claude Desktop 的更新说明与隐私条款，并对本地敏感环境做访问隔离。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html">Anthropic ends Claude Desktop fraud test after privacy backlash</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/anthropic-fraud-prevention-test-ai-users-data-scan">Anthropic turns off cybersecurity test after AI scanned users ’ desktops</a></li>
<li><a href="https://finance.yahoo.com/technology/article/anthropic-axes-claude-desktop-fraud-prevention-test-amid-privacy-criticism-175927406.html?fr=sycsrp_catchall">Anthropic axes Claude desktop &#x27;fraud prevention test&#x27; amid ...</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#cybersecurity`, `#privacy`, `#ai-safety`, `#incident`

---

<a id="item-frontier-ai-4"></a>
### [Anthropic 用 Claude 筛出 270 个生物猜想，拟出资至多 1 亿美元验证](https://news.google.com/rss/articles/CBMihwJBVV95cUxOQ2wwWlc0T2dhemYzUXctdUlURS0tcVRvMG16c0o5TkhHTzM2ckJjaDFJeVdIZ19ieHpTX1ZXTC1VYTdtZWxQc25BTTdoUlI4Nlp2alJRZlJzM2pob0ZRYjFqb1JQaUllcW1sSW5lSnUzRnc2TXBvQkxMZ3poNG81am45MnV4dUV3Nm01UkRsVXVxLUUtd1YwSnNoVWRaYU40UVZHWkctSTFxMG9sUHVCeloyZ0gxSE5MLTNNeUdPc28yZ3BDbjV3ampTWi1HRUR5M2NzRkhtZTF1OWNpRXhjLVgwcnhzc2FJY2RSaGt0bVQ1NTh6MFUyMTM0WVA3RXlGWjRIYnliVQ?oc=5) ⭐️ 7.0/10

据 Smithsonian Magazine 报道，Anthropic 的 AI 发现了 270 个潜在的生物学“发现”，公司将为科学家提供最高 1 亿美元资金，用于测试和验证这些线索。该报道目前仅给出标题级信息，未披露项目名称、时间表、所用 Claude 模型或具体方法论，因此资金安排与验证机制仍属报道所述，而非详细公布的正式计划。

google\_news · Smithsonian Magazine · 12月29日 16:38

**「背景」** 外部报道进一步称，这些猜想由 Claude 智能体筛查公开基因组数据产生，Anthropic 从约 230 万条线索中筛选出 270 个尚未确认的想法，并向独立实验室开放最高 1 亿美元的资助计划；其中一条猜想指向土壤细菌中可能存在第 23 种遗传编码氨基酸。上述细节来自二手报道，尚待 Anthropic 官方材料确认。

**「影响」** 对构建科学发现工作流的开发者而言，这是一个将智能体生成假设与外部实验室独立验证、专项资助配套起来的案例；后续验证结果也将检验 Claude 生成生物学猜想的可靠性与筛选管线的实际价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.lyntev.com/news/anthropic-claude-conjectures-biology-grants">Claude Conjectures: 270 AI biology ideas and Anthropic grants</a></li>
<li><a href="https://opencheese.dev/blog/anthropic-human-labs-check-claude-biology-conjectures-possible-23rd-amino-acid">Anthropic Wants Human Labs to Check Claude&#x27;s Biology Conjectures...</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#claude`, `#ai-for-science`, `#research-funding`, `#biology`

---

<a id="item-frontier-ai-5"></a>
### [OpenAI 展示在 Codex 中用 GPT-6.3 Astra 生成虚拟场景音景](https://x.com/OpenAIDevs/status/2137989116163707147) ⭐️ 6.0/10

OpenAI Developers（@OpenAIDevs）发布演示，展示在 Codex 中结合声音生成与 GPT-6.3 Astra，为三个虚拟环境制作音景：反重力游泳池、国际空间站复刻和阿尔卑斯山翼装游戏。该帖是官方实践展示，未公布新模型、定价、配额或可用范围变化。

twitter · OpenAI Developers · 12月29日 19:08

**「背景」** 据公开说明，OpenAI 已在 ChatGPT 和 Codex 中提供声音生成，覆盖所有付费 ChatGPT 方案的桌面端与网页端；OpenAI 还推荐使用 GPT-6.3 Astra 将生成声音与视觉线索同步，并可观看视频、试听后继续修改。

**「影响」** 使用 Codex 制作游戏或仿真原型的开发者，可参考该演示把声音生成纳入素材迭代流程，并用 GPT-6.3 Astra 根据画面调整音效；生产环境仍需另行评估音质、版权与集成成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://community.openai.com/t/sound-generation-in-chatgpt-and-codex/1447015">Sound generation in ChatGPT and Codex - Announcements...</a></li>
<li><a href="https://news.sulat.com/2026/12/24/chatgpt-codex-sound-generation/">ChatGPT and Codex sound generation , tested - Sulat AI &amp; Tech News</a></li>

</ul>
</details>

**标签**: `#openai`, `#codex`, `#gpt-6.3-astra`, `#sound-generation`, `#demo`

---

<a id="item-frontier-ai-6"></a>
### [Google Research 开源 Agile Deliberation 主观图像分类框架](https://x.com/GoogleAI/status/2137940655716356180) ⭐️ 6.0/10

Google AI 官方推文介绍 Google Research 的开源框架 Agile Deliberation：它把 human-in-the-loop 机器学习从“人给标签、模型学习”的单向流程，改为围绕主观概念进行双向协作，帮助用户逐步澄清“健康食品”“鼓舞人心的艺术”等模糊标准，并训练更符合意图的图像分类器。该框架强调通过棘手边缘案例（如热狗是否算三明治）发现和修正定义，而不是要求用户一开始就写出完美标签或长提示；推文未给出基准、版本或性能数据。

twitter · Google AI · 12月29日 15:55

**「背景」** 据 MarkTechPost 和 Nakoda News 报道，Google Research 已开源 Agile Deliberation 的代码，相关论文《Agile Deliberation: Concept Deliberation for Subjective Visual Classification》发表于 CVPR 2026；Google Research 博客则将其定位为从单向标注转向人机共同细化概念。

**「影响」** 对需要处理“健康食品”“鼓舞人心的艺术”等主观标签的团队，这一框架提供了可操作的替代路径：不必先写出完备定义或长提示，而是围绕边缘案例与模型迭代澄清意图。采用前仍需自行验证分类一致性、标注成本与主观偏差，因为官方帖子未提供基准或性能数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/11/04/google-agile-deliberation-subjective-image-classifiers/">Google AI Research Releases Agile Deliberation Framework for...</a></li>
<li><a href="https://news.nakoda.ai/article/google-research-open-sources-agile-deliberation-subjective-image-classifiers">Google Open - Sources Agile Deliberation , a Tool for... - Nakoda News</a></li>
<li><a href="https://research.google/blog/agile-deliberation-how-ai-helps-humans-define-the-gray-areas/">Agile Deliberation : How AI helps humans define the gray areas</a></li>

</ul>
</details>

**标签**: `#google`, `#google-research`, `#open-source`, `#human-in-the-loop`, `#machine-learning`

---

<a id="item-frontier-ai-7"></a>
### [Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 建模并直接打印](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 5.5/10

Simon Willison 在博客中记录了一次亲身体验：他在 Mac 上使用 OpenAI 的 Skydive 语音控制在 Bambu Studio 中工作，口头描述一个简单 3D 物体，Skydive 完成建模并把它直接发送到打印机。他把这称为自己经历过的最接近“钢铁侠贾维斯”的体验。该内容属于个人轶事式演示，并非 OpenAI 官方发布或技术细节报告，文中未给出配置步骤或性能数据。

rss · Simon Willison · 12月30日 01:28

**「背景」** Skydive 是 OpenAI 于 2026 年 12 月 14 日推出的电脑操作接口，用户通过语音或文字下达指令，即可在实时画面中看到它执行（tool-1-1）。使用时需在 Mac 或 Windows 上的 ChatGPT 桌面应用中调用，它既可引导用户操作，也可代为执行（tool-1-2）。OpenAI 声称该功能速度超过其既有电脑操作能力 10 倍以上（tool-1-1）。

**「影响」** 这个案例显示桌面语音代理已能串联“描述需求—在专业桌面软件中建模—触发物理输出”的完整多步工作流，开发者可据此评估 Skydive 在本地专业软件（如 3D 打印切片工具）而非浏览器场景中的可控性与可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows">Using Skydive on Mac and Windows - OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#openai`, `#skydive`, `#voice-control`, `#3d-printing`, `#ai-agents`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

oss-security 披露了名为 ConfusedTCP 的 Linux 内核漏洞，称攻击者可在默认配置下远程造成内核内存破坏。该条目未附完整技术细节，因此具体受影响版本、利用条件和严重性尚不能仅凭所给材料独立核实。社区讨论集中在临时 iptables 缓解命令的归档错误，以及 IPv6 套接字兼容 IPv4 的设计是否应继续保留。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题被跟踪为 CVE-2026-157840。OpenCVE 与 Ubuntu 的漏洞条目指出，tcp\_v4\_err\(\) 和 udp\_err\(\) 会按 IPv4 地址字段反查发送被引用数据包的套接字，而从不发送 IPv4 的 IPv6 套接字在这些字段中保存 LOOPBACK4\_IPV6 占位地址 127.0.0.6，远程发送方可能借此把 ICMP 错误关联到错误套接字；修复方向是让 IPv4 路径忽略此类套接字的 ICMP 错误。另有报道称，利用需要服务器同时支持 IPv4 和 IPv6 并开放 TCP 端口。

**「影响」** 根据 oss-security 的披露，远程内核内存破坏自 Linux v3.6（2012-09-30）起就可能发生：内核会跟随相关套接字指针找到 per-CPU 统计计数器并递增它，进而破坏内核内存，可能导致内核崩溃，也可能造成远程代码执行。

**「社区讨论」** 评论中，jwilk 提醒邮件列表归档把 iptables 缓解命令误当成邮箱地址而改写，并给出了正确命令；wahern 则表示 OpenBSD 已移除 IPv6 套接字使用 IPv4 的能力，认为这类兼容特性增加了不必要的内核复杂性。grey-area 质疑补丁发布后的披露流程，并指出 7.4 不受影响，反驳“影响所有版本”的说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-157840">CVE-2026-157840 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-157840">CVE-2026-157840 | Ubuntu</a></li>
<li><a href="https://arabhardware.net/en/news/confusedtcp-linux-kernel-flaw">ConfusedTCP Linux flaw can crash servers | ArabHardware</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#networking`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [26 年 glibc 缺陷被指可致本地无密码提权](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究报告称，一个存在约 26 年的 glibc 缺陷可让本地用户无需密码取得 root 权限，受影响的是使用相关 glibc 的 Linux 系统。报告把问题指向 glibc 的字符集与环境变量处理，社区讨论则集中在其对字符串操作的使用。现有材料没有提供完整利用条件或复现脚本，也未给出独立验证结果，因此实际影响范围仍需核实。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该问题据报已存在 26 年；外部检索结果将其编号为 CVE-2026-136270，并称普通用户可影响 su 错误消息所用字符集。另有检索结果称，攻击面是 setuid 程序对 OUTPUT\_CHARSET 的处理，涉及 glibc 2.2 至 2.44，Ubuntu 和 Debian 已发布修复包。

**「影响」** 对运行受影响 glibc 的多用户 Linux 主机而言，本地普通账户可能借 setuid 程序绕过密码直接取得 root，因此仅靠账户权限隔离不足以降低风险。运维方需要把 glibc 版本和 setuid 程序清单纳入紧急排查。

**「社区讨论」** 有评论者将原因归结为一连串危险的字符串处理：特权环境变量黑名单漏掉 OUTPUT\_CHARSET、字符集名称可携带替换规则、未知选项被忽略，以及以 NUL 分隔的列表，使字节能够被夹带。另有读者表示原文没有提供 exploit.py，因而无法自行复现验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Troomi 儿童设备“军用级安全”宣传遭渗透测试质疑](https://pentester.ca/blog/troomi) ⭐️ 8.0/10

一篇针对 Troomi 儿童设备的渗透测试分析称，该公司宣传的“军用级安全”在实际中并不成立，核心问题集中在认证与授权失效等严重安全缺陷。该分析将实际安全状况形容为“零级安全”，其结论主要关系到使用这些设备的家庭和关注消费级儿童设备安全的工程师。公开材料未提供受影响的设备型号、固件版本、漏洞数量或厂商修复状态，因此目前只能确认存在这一分析结论，尚无法核实具体漏洞和处置情况。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** Troomi 销售面向儿童的 Samsung 设备，搭载其专有的 KidSmart OS，并在官方博客和媒体报道中宣称提供“军用级安全”与操作系统层面的防黑客软件（tool-2-1、tool-2-2、tool-2-3）。这一营销定位正是此次渗透测试分析用来对照实际安全表现的背景。

**「影响」** 对家长、学校及其他采购者而言，这篇分析提示不能把“军用级安全”直接当作采购依据；在受影响范围和修复状态得到说明前，应要求厂商提供认证与授权缺陷的具体处置信息。

**「社区讨论」** 在 Hacker News 讨论中，tptacek 批评 OWASP 用 BOLA、BOPLA、BFLA 等新术语重命名旧的授权失败问题，认为这种分类反而模糊了管理员提权、ID 递增等具体问题。另有评论者分享了旧系统只要请求带有有效令牌就全部放行的经历，也有人称 AI 渗透测试虽不断暴露问题，但至少自己的实现没有出现“认证完全不起作用”的情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://troomi.com/blog/safe-apps-for-kids/">Safe Apps for Kids | Troomi Kid -safe Smartphones</a></li>
<li><a href="https://www.ksl.com/article/50707348/perfect-back-to-school-device-troomi-wireless-offers-military-grade-security-for-peace-of-mind">Perfect back-to-school device: Troomi Wireless offers military - grade ...</a></li>
<li><a href="https://www.safewise.com/kids-safety/phones/troomi/">Troomi Kids Smart Phone Review | SafeWise</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability disclosure`, `#authorization`, `#consumer devices`, `#OWASP`

---

<a id="item-tech-news-4"></a>
### [40C3 演讲：隐私是手段，不是目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在 40C3 的一场演讲中，讲者提出隐私被错误地当成目的本身，而不是实现其他目标的手段，并由此引出 PETs 是否真正提供隐私、以及这种框架对行动与监管是否重要的讨论。视频已发布，内容是对隐私工程框架的概念性批评，而非新工具或实测结果。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 根据会议页面，隐私已从活动人士的诉求变成监管、资助项目、产品开发和学术研究的中心议题。该演讲在这一背景下重新审视隐私工程，旨在判断 PETs 在哪些情况下即使消除了信息流，也不足以证明部署可取，甚至可能保留或强化权力关系。

**「社区讨论」** 评论区的主要分歧是框架争论是否切题：有评论者认为，在强制实名、限制 VPN 和设备、应用普遍记录行为的现实中，纠结“手段还是目标”无助于已经恶化的个人隐私。另有评论者认为演讲混淆了 PETs 与隐私——PETs 不等于隐私，隐私仍是目标；也有人认为人权本身就是目标，把它当作手段会滑向功利主义权衡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal">We have forgotten that privacy is a means , not a goal - media . ccc . de</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal/">We have forgotten that privacy is a means, not a goal - 40C3</a></li>

</ul>
</details>

**标签**: `#privacy`, `#privacy-enhancing technologies`, `#surveillance`, `#technology policy`, `#conference talk`

---

<a id="item-tech-news-5"></a>
### [EWM：在 Emacs 中运行的 Wayland 合成器](https://codeberg.org/ezemtsov/ewm) ⭐️ 7.0/10

EWM 是一个让 Emacs 用户通过 Emacs Lisp 管理桌面的 Wayland 合成器，项目在 Hacker News 上发布后受到 Emacs 社区关注。评论者报告可用 Elisp 即时调整整个桌面，但也有人把它视为需要先试用的替代方案。现有材料未给出支持的系统、版本或稳定性说明，因此其成熟度仍需自行验证。

hackernews · long\_\_\_\_cat · 12月29日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**「背景」** 在 Wayland 中，窗口管理职责由合成器承担；EmacsConf 2022 的一场演讲提出让 Emacs 成为 Wayland 合成器，并说明了实现思路。EWM 将这一构想做成 Emacs 动态模块：窗口管理由 Emacs Lisp 驱动，底层合成器采用 Rust 和 Smithay，图形应用以普通 Emacs 缓冲区呈现。

**「社区讨论」** 有评论者称已在使用，并认为能用 Elisp 随意调整整个桌面是改变工作方式之处；另一位评论者则称这是“多年梦想成真”，并链接到 2022 年的同题讨论。也有 Emacs 用户认可项目本身，但明确表示因不喜欢 Wayland 而留在 X11；一位潜在采用者说会先试用一段时间再决定是否替换现有开发环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ezemtsov/ewm">GitHub - ezemtsov/ewm: ewm mirror · GitHub</a></li>
<li><a href="https://emacsconf.org/2022/talks/wayland/">Emacs should become a Wayland compositor - EmacsConf - 2022</a></li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#Window Management`, `#Open Source`

---
{% endraw %}
