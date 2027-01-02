---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

{% raw %}
> 从 43 条内容中筛选出 8 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [Anthropic 承认误将 Claude 聊天标题与位置数据发给反欺诈厂商 Sift](#item-frontier-ai-1) ⭐️ 8.0/10
2. [Codex Desktop 关闭 analytics 仍上传原始 Git diff；Anthropic 承认向 Sift 共享聊天标题与位置数据](#item-frontier-ai-2) ⭐️ 7.0/10
3. [纽约 RAISE Act 生效：OpenAI、Anthropic、Google 等 AI 公司纳入监管](#item-frontier-ai-3) ⭐️ 7.0/10
4. [路透：Anthropic 将在隐私事件后审计数据实践与供应商关系](#item-frontier-ai-4) ⭐️ 6.0/10

**科技新闻**
1. [Show HN：OoOpsie 乱序 CPU 流水线模拟器](#item-tech-news-1) ⭐️ 8.0/10
2. [微软 TRELLIS.3 页面发布，模型权重尚未提供](#item-tech-news-2) ⭐️ 7.0/10
3. [Travis CI 宣布 2027 年 6 月 30 日后关闭在线平台](#item-tech-news-3) ⭐️ 7.0/10
4. [2026 年 LLM 回顾：工具循环与想象力级模型](#item-tech-news-4) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [Anthropic 承认误将 Claude 聊天标题与位置数据发给反欺诈厂商 Sift](https://news.google.com/rss/articles/CBMinAFBVV95cUxQN1QxMEJjVVpFOHRFQTRCbHNYUDlENzVzWC1fRlBNS1dEY1d2a2xUMEhzaWJvV3l6b0pmcGo4RVVQY2dLNllxbDB5ZDVKRklXemM3cURxR3haNUpBMU5ENmp1LURURE1HQlh0X3UwZkJjMmNOT0VaZDVNaldOQ0EyRU1WaEhtMzVkZUMtMkswZFhxWmZZNXJkdXlaNlg?oc=5) ⭐️ 8.0/10

Anthropic 承认“无意中”将 Claude 用户的聊天标题、项目标题和 Artifact 标题发送给外部反欺诈公司 Sift，时间跨度超过两年（多家媒体报道为 2.5 年），在有限情形下还一并发送了移动端位置数据。该消息由 Anthropic 官方支持页面及 Business Insider、The Verge、Bloomberg、Forbes、Engadget 等多家媒体确认；这是已发生的数据处理事件，而非计划中的改动。目前披露的信息称发送范围限于上述标题类数据与少量位置数据，未提及对话正文内容。

google\_news · Business Insider · 1月1日 04:53

**「背景」** 据 The Hacker News 与汇总报道，Anthropic 在此事公开前几天刚因用户反对而从 Claude Desktop 应用中移除了一个设备指纹模块，随后又披露了向 Sift 误传数据的长期问题。Anthropic 在官方支持文档中确认，误发内容为聊天、项目和 Artifact 标题，并在部分情况下包含移动端位置数据。

**「对用户的影响」** Anthropic 说明这些标题多为 Claude 自动生成的简短摘要，但用户直接编辑过的标题可能逐字引用提示词，因此含敏感信息的会话或项目名应视为已暴露；Sift 已保证不会用这些标题数据训练模型。另据媒体报道，Sift 本就列在 Anthropic 公开的第三方子处理者清单中，负责“欺诈与滥用检测”（有 Claude Desktop 用户在被发往 Sift 的请求中发现了私密对话的标题），因此关心数据流向的用户可据此核查自己的会话命名习惯与桌面端数据请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html">Anthropic Admits Sharing Claude Chat Titles With Fraud Detection ...</a></li>
<li><a href="https://bingx.com/en/news/post/anthropic-admits-sharing-claude-chat-titles-with-fraud-detection-firm-for-years">Anthropic Confirms 2 . 5 - Year Sharing of Claude Chat Titles With Sift</a></li>
<li><a href="https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider">Chat titles and location data erroneously shared with our fraud ...</a></li>
<li><a href="https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider">Chat titles and location data erroneously shared with our fraud...</a></li>
<li><a href="https://news.sulat.com/2026/12/30/claude-desktop-sift/">Claude Desktop’s other two device checks: Sift ... - Sulat AI &amp; Tech News</a></li>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/claude- sift -beacon-evidence · GitHub</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#privacy`, `#security-incident`, `#data-protection`

---

<a id="item-frontier-ai-2"></a>
### [Codex Desktop 关闭 analytics 仍上传原始 Git diff；Anthropic 承认向 Sift 共享聊天标题与位置数据](https://aihot.news/daily/2027-01-02) ⭐️ 7.0/10

AIHOT 2027-01-02 日报收录了两起隐私/遥测事件。其一，作者在隔离的 Debian 13 Docker 环境中独立复现：Codex Desktop 的 Linux ARM64 版本 26.1218.102019（附带 Codex CLI 0.180.0-alpha.5.1）在 analytics.enabled = false 且本地关闭模型训练开关后，仍会上传原始 Git diff；该结论来自用户实测复现，非 OpenAI 官方说明。其二，Anthropic 承认长期错误地向欺诈检测供应商 Sift 共享用户数据，并有一名工程负责人就此致歉。该日报属于聚合摘要，未提供更多官方细节；同一日报另有 SpaceXSI 开启 Grok 5 测试的条目与本次主题无关。

rss · AIHOT 日报 · 1月2日 00:00

**「背景」** 据 Anthropic 官方支持文档与媒体报道，其“无意间”将聊天、项目与 artifact 标题发送给了用于识别虚假账号和欺诈的供应商 Sift，在部分有限场景下还共享了移动端位置数据，持续时间约 2.5 年；Anthropic 表示 Sift 并不需要这些数据，也不应发送 \[tool-2-1\]\[tool-2-2\]\[tool-2-3\]。聊天标题可能嵌入了完整提示词片段，因此该事件涉及的隐私面比表面更广 \[tool-2-1\]。Codex Desktop 侧未提供官方回应或既往遥测策略基线，具体触发条件只能以用户的复现记录为准。

**「影响」** 对开发者而言，Codex Desktop 的 analytics 开关不能视为数据外发的可靠边界：在含敏感代码的仓库中使用该客户端前，建议通过网络出口审计/防火墙规则确认是否有 diff 内容外传，或改用可自行审查的 CLI 与托管模型配置。Claude 用户则需注意，聊天标题（可能包含提示词内容）已被归入可选遥测权限之外的外发范围，敏感项目应避免在标题中写入关键信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bingx.com/en/flash-news/post/anthropic-admits-sharing-claude-chat-titles-with-fraud-detection-firm-for-years">Anthropic Admits Sharing Claude Chat Titles With Fraud Detection...</a></li>
<li><a href="https://www.zerohedge.com/ai/weve-found-some-mistakes-anthropic-admits-claude-leaked-chat-titles-spyware-lawsuits-roll">&quot;We&#x27;ve Found Some Mistakes&quot;: Anthropic Admits ... | ZeroHedge</a></li>
<li><a href="https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider">Chat titles and location data erroneously shared with our fraud...</a></li>

</ul>
</details>

**标签**: `#openai`, `#codex`, `#anthropic`, `#privacy`, `#telemetry`

---

<a id="item-frontier-ai-3"></a>
### [纽约 RAISE Act 生效：OpenAI、Anthropic、Google 等 AI 公司纳入监管](https://news.google.com/rss/articles/CBMijAFBVV95cUxQSmdYUl9iaXhuS2U0R2ppVy1rZkNPbGRaWS1sUXVLRS16MkQwQTVBUW1FdFRZR1lxTDRvRjh5VGhqOWx1X1FNWnkxOGhFV2hrc3RwVGNGNDdWUWJZR0tEQ0t3X0FzeGhzdkJka0ZfX0JHTjVCNkpKTHBEaFE3c2FFaUxPa2d1NlQ5YTRtMdIBkgFBVV95cUxPNHhfTWEwdjhEZFdmOXJxQ0V0QmlsNVVyaDJrVGNjOGZ3WlpCbERIQlBGLUczWEZmaXBtWmJUcmpqQjVRQVpJYmEwOXAwLXkyUXZHVlJUZm9oYTJZMTgxT01qc1Zla2tZT0lLWVlXN2FWTlFnNF9YWkRTdzhqOXJxUEUxVnNwM0cxeHNMeS1GOHE2dw?oc=5) ⭐️ 7.0/10

CNBC 报道称，纽约州《RAISE Act》于 1 月 1 日生效，OpenAI、Anthropic、Google、Meta 及其他 AI 公司将被纳入监管。该报道未提供具体条款、执行细节或公司回应，因此尚不清楚各公司需采取的具体合规步骤。

google\_news · CNBC · 1月1日 11:00

**「背景」** 纽约州《RAISE Act》（负责任 AI 安全与教育法）由州长 Kathy Hochul 于 2025 年 12 月 19 日签署，此前州议会于 2025 年 6 月通过，并在经章节修正后于 2027 年 1 月 1 日生效（tool-1-3）。州政府新闻稿称该法现已生效，对最强 AI 系统开发者施加全美领先的安全规则（tool-1-2）。CNBC 报道称，Anthropic、Google、Meta、Microsoft、OpenAI 和 SpaceX 六家公司已向纽约州注册并将受该法约束；报道还提到 72 小时的 AI 安全事件报告时限，且 OpenAI 与 Anthropic 支持该法同时继续呼吁联邦 AI 安全标准（tool-1-1）。

**「影响」** 对在上述实验室模型上构建产品或服务的开发者而言，需要将纽约州合规要求纳入供应商评估，并关注模型提供方是否更新使用条款、审计义务或安全事件通报流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2027/01/01/new-york-raise-act-ai-safety-incident-reporting.html">NY RAISE Act sets 72-hour AI safety reporting deadline</a></li>
<li><a href="https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20270101">Governor Hochul Holds AI Developers Accountable As New York’s ...</a></li>
<li><a href="https://www.wiley.law/alert-New-York-Finalizes-RAISE-Act-for-Frontier-AI-Models-Law-Takes-Effect-January-1-2027">New York Finalizes RAISE Act for Frontier AI Models; Law ...</a></li>

</ul>
</details>

**标签**: `#openai`, `#anthropic`, `#gemini`, `#regulation`, `#policy`, `#raise-act`

---

<a id="item-frontier-ai-4"></a>
### [路透：Anthropic 将在隐私事件后审计数据实践与供应商关系](https://news.google.com/rss/articles/CBMisAFBVV95cUxPaDBkVGJhR2kyXzlsWGZ2RFJKVmw0ek9nUjRMX0hpTkRfMm40LU9TT2RIVjFBVlVERUxWenFFb2tHX3JyX0hteXpXSnRHTGN3TDF0TWY0Tmt4ZGllT3k0b2J0elphQzVhWGlQLXRodVdQcTAtTjB2ZVRqbHZrSk9GZ3JhUzFPU2doaUJic0RNRWljelN4M0ZvSV9IU1pwSmtyNGpwQTh5SkhoSFlCQWdMWg?oc=5) ⭐️ 6.0/10

据路透社报道，Anthropic 将在发生隐私事件后审计其数据实践和供应商关系。现有报道未披露审计的具体范围、时间表、涉及的隐私事件细节或官方确认信息。

google\_news · Reuters · 1月1日 14:07

**「背景」** 据媒体报道，Anthropic 是在一周内披露两起隐私事件后启动上述审查的，其首席技术官于周四确认了这一安排。相关报道称，事件涉及从 Claude 用户处收集的信息；工程负责人 Rahul Patil 公开道歉，并表示公司将发布隐私原则、立即审计所有供应商关系，并审查自身数据收集实践。上述细节来自媒体报道，仍待 Anthropic 官方公告核实。

**「影响」** 使用 Claude 的企业和开发者应重新检查通过该服务提交的数据范围及第三方供应商依赖，并关注 Anthropic 承诺发布的隐私原则与供应商审计结果，以判断合规和数据处理流程是否需要调整。报道还称 Anthropic 将增加人员与基础设施投入，但未给出具体时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nypost.com/2027/01/01/business/anthropic-to-audit-data-practices-vendor-ties-after-privacy-incidents/">Anthropic to audit data practices , vendor ties after privacy incidents</a></li>
<li><a href="https://www.israelnationalnews.com/news/440208">Anthropic launches privacy review after two data collection incidents</a></li>
<li><a href="https://www.htx.com/feed/news/1746182/">Anthropic (ANT.US) engineering lead Rahul Patil publicly apologized...</a></li>
<li><a href="https://nypost.com/2027/01/01/business/anthropic-to-audit-data-practices-vendor-ties-after-privacy-incidents/">Anthropic to audit data practices , vendor ties after privacy incidents</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2027/01/01/anthropic-vows-review-of-data-practices-after-privacy-incidents">Anthropic vows review of data practices after privacy incidents | FMT</a></li>
<li><a href="https://www.htx.com/feed/news/1746182/">Anthropic (ANT.US) engineering lead Rahul Patil publicly apologized...</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#claude`, `#privacy`, `#data-governance`, `#policy`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Show HN：OoOpsie 乱序 CPU 流水线模拟器](https://ooopsie.dev/) ⭐️ 8.0/10

Matt Godbolt 以 Show HN 形式展示了 OoOpsie，这是一个面向乱序执行 CPU 流水线的交互式可视化与模拟器，并提供多种 CPU 类型供实验。网站注明其制作大量借助 AI 辅助，作者链接的说明文章提供了更多细节。材料未列出具体 CPU 型号、版本或模拟准确度的独立验证结果。

hackernews · mattgodbolt · 1月1日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**「背景」** 乱序执行允许处理器在数据依赖允许时绕过程序顺序执行指令，以隐藏执行延迟，但这种行为涉及流水线阶段、资源竞争和指令退休时序，单看代码不易理解。Matt Godbolt 此前因 Compiler Explorer 和 Decompiler Explorer 为人所知，这些工具同样把编译器和二进制分析的底层细节呈现给开发者。

**「影响」** 有评论者反馈该界面对手机屏幕而言信息过于密集，需要转到电脑上操作；因此若用于课堂演示或个人探索，桌面浏览器是更实际的入口。

**「社区讨论」** 有评论者认为它是方便的教学工具，但建议去掉 3D 界面，理由是 3D 对二维可视化没有明显帮助，还可能更模糊、更慢；另有人希望作者制作配套讲解视频。还有评论者指出，若需要命令行中的同类流水线时间线信息，可以使用 llvm-mca。

**标签**: `#CPU microarchitecture`, `#out-of-order execution`, `#simulation`, `#visualization`, `#developer tools`

---

<a id="item-tech-news-2"></a>
### [微软 TRELLIS.3 页面发布，模型权重尚未提供](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软上线了 TRELLIS.3 的 3D 生成模型项目页面，面向游戏资产制作、3D 打印等需要生成三维模型的用户。当前页面没有提供可用的模型权重，也缺少详细技术资料，因此尚无法判断这一版本相较 TRELLIS 2 的实际改进。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** 3D 生成模型通常根据图像或提示生成三维网格，但生成的资产往往还需要处理网格质量、比例和骨骼绑定，才能进入游戏或打印工作流。社区评论显示，前代 TRELLIS 2 已被用于从图像生成游戏皮肤等实际制作流程，TRELLIS.3 是在这一基础上的新版本。

**「影响」** TRELLIS.3 的 GitHub 仓库说明，预训练权重的发布需经批准；仓库中的 configs/shape.json 只描述网络结构，并不是检查点，示例还要求单独提供包含权重和完整推理配置的目录。因此在权重获批并提供之前，开发者无法直接按示例运行推理。

**「社区讨论」** 有评论者称，他已把 TRELLIS 2 用于一款可提示生成角色皮肤的游戏，流程包括图像生成、45 段皮肤动画视频以及基于视频的骨骼映射。另一名开发者则根据自身经验认为，这类模型远看效果不错，但若不配合合适工作流，结果常会有偏差或面数过高，难以直接得到可用的游戏资产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>

</ul>
</details>

**标签**: `#3D generative models`, `#Microsoft`, `#AI for game development`, `#3D printing`, `#model release`

---

<a id="item-tech-news-3"></a>
### [Travis CI 宣布 2027 年 6 月 30 日后关闭在线平台](https://news.ycombinator.com/item?id=51150413) ⭐️ 7.0/10

Travis CI 已通知用户，其在线 CI/CD 平台将在 2027 年 6 月 30 日之后停止提供，在此之前服务照常运行。该通知将停运归因于竞争格局发生显著变化，但没有说明迁移安排、数据导出或替代服务。仍依赖 Travis CI 的团队和开源项目需要在截止日期前完成迁移。

hackernews · smsm42 · 1月1日 18:48

**「背景」** 据 curl 项目此前的 issue 记录，Travis CI 曾把服务从 travis-ci.org 迁到 travis-ci.com 并关闭旧站点，开源项目需在新站申请开源免费层。

**「影响」** 对仍在 Travis CI 上运行构建的团队和开源项目而言，实际后果是必须在 2027 年 6 月 30 日前迁出；通知没有提供迁移安排或替代服务信息，因此需要自行评估现有流水线的迁移路径。

**「社区讨论」** 评论多将其视为一个时代的结束：有用户回忆 Travis 在 2015 年前后是主流托管 CI，并感叹如今 CI 市场过于拥挤；也有人称它是自己第一个开源项目的 CI，界面和细节很有性格。另有评论质疑，在 CI 需求旺盛的情况下 Travis 为何仍停运，并担忧免费层模式正变得越来越难维持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/curl/curl/issues/7150">travis - ci shuts down the free tier for us · Issue #7150 · curl/curl · GitHub</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#Travis CI`, `#developer tools`, `#open source infrastructure`, `#industry news`

---

<a id="item-tech-news-4"></a>
### [2026 年 LLM 回顾：工具循环与想象力级模型](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐️ 7.0/10

Simon Willison 的第四份年度 LLM 回顾把 2026 年概括为“工具在循环中运行”的一年：他写道，代理已成为一类有用的软件，“95% 的代码由 AI 编写”不再令人意外，并称这一商业模式让 Anthropic 完成了万亿美元级 IPO。文章按能力把前沿模型分为三类：2025 年 11 月的 GPT-5.1 与 Claude Opus 4.5 属“代理级”，2026 年 6 月的 Claude Fable（及 Mythos）5 等属“目标级”，最新代表是 12 月 21 日的 Claude Opus 5.6、12 月 11 日的 GPT-6.3 Astra 和 11 月 18 日的 Gemini 4 Neon。作者将“想象力级”定义为：只要能想象出软件且技术上可构建，模型就能替你构建；Grok 5 在 12 月 31 日宣布但尚未全面可用，能否加入该行列取决于其基准表现。文中还提到漏洞大量出现、黎曼假设和密码学风险，以及递归自我改进的早期迹象，但所提供的正文在此处截断，无法核对具体论证。

rss · Simon Willison · 1月1日 23:58

**「背景」** Willison 在 2024 年指出“代理”一词缺乏统一含义，2025 年则认为“代理就是在循环中运行工具以达成目标”已成为可信定义；2026 年的回顾正是在此基础上评估该模式能走多远。据外部报道，Anthropic 于 2026 年 11 月 19 日上市，初始估值约 1.5 万亿美元，首日收盘估值约 1.3 万亿美元，为当时最大 IPO。在模型发布节奏上，外部报道称 Claude Opus 5.6 于 12 月 21 日发布后以 65 分居 Artificial Analysis 智能指数首位，GPT-6.3 Astra 为 61 分，Gemini 4 Neon 为 59 分。

**「影响」** 对开发者而言，这一回顾把模型评估重点放在多轮工具调用中维持目标的能力；文章认为，代理若在中途丢失目标，完成任务的效果会明显下降，因此在选择编码代理或自动化工作流模型时，目标保持能力将比单次生成质量更关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.opb.org/article/2026/11/19/anthropic-one-and-half-trillion-dollar-company-biggest-ipo/">Anthropic set to begin trading as a $1.5 trillion company in ...</a></li>
<li><a href="https://www.reuters.com/legal/transactional/anthropic-prices-blockbuster-ipo-83-share-source-says-2026-11-18/">Anthropic valued at $1.5 trillion as IPO raises record $81 ... Anthropic closes first day of public trading at $1.3tn ... Anthropic’s Trillion-Dollar Debut Is Watershed Moment for A.I ... Anthropic At $2 Trillion: Is AI Entering Bubble Territory? The Anthropic IPO by the numbers, from a possible valuation ...</a></li>
<li><a href="https://academy.codearia.com/en/articles/claude-opus-5-6-benchmarks-vs-astra-neon">Claude Opus 5.6 benchmarks vs GPT-6.3 Astra and Neon</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#AI-assisted software development`, `#AI industry trends`, `#annual review`, `#recursive self-improvement`

---
{% endraw %}
