---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 11 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [OpenAI 确认 Codex 桌面版关闭分析后仍上传本地代码](#item-frontier-ai-1) ⭐️ 8.0/10
2. [Claude Desktop 被指经伪装子域名向第三方 Sift 发送明文聊天标题](#item-frontier-ai-2) ⭐️ 8.0/10
3. [Claude 用户起诉 Anthropic，指控 Umber Finch 扫描软件充当间谍软件](#item-frontier-ai-3) ⭐️ 7.0/10
4. [Anthropic 将在隐私事件后审计数据实践与供应商关系](#item-frontier-ai-4) ⭐️ 6.0/10
5. [黑客圣诞期间瞄准 Anthropic，Google 代码遭暴露](#item-frontier-ai-5) ⭐️ 5.5/10

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 披露 1.8 万亿参数和训练规模，仍处闭测](#item-tech-news-2) ⭐️ 8.0/10
3. [Science 讨论 AI 审计科学论文的承诺与争议](#item-tech-news-3) ⭐️ 7.0/10
4. [Brendan Gregg 谈用 LLM 提示词做性能分析](#item-tech-news-4) ⭐️ 7.0/10
5. [《What Do People Do All Day?》谈工作与自动化](#item-tech-news-5) ⭐️ 7.0/10
6. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [OpenAI 确认 Codex 桌面版关闭分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI 确认 Codex 桌面应用（ChatGPT Desktop）存在隐私 bug：即使用户关闭训练和 analytics，应用仍会在一次任务回合结束后上传本地代码变更；据复现描述，上传范围还包括 .gitignore 之外的未跟踪文件（如 .env.local），且未做文件名过滤或密钥脱敏。OpenAI 核心产品负责人 Tibo 在公开回应中称，这是 6 月引入的 bug，训练关闭由服务端强制执行，并确认本次事件中数据未被用于训练。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 此前 11 月的独立 Codex 审计已指出存在 Git diff 分析事件，研究者随后在全新隔离安装中复现了当前桌面版行为；外部报道称该问题可追溯至 6 月的改动。

**「影响」** 外部报道称 OpenAI 已禁用相关功能并删除已上传数据，但未披露受影响用户数；开发者在确认修复前应检查桌面客户端工作区中未被 .gitignore 覆盖的 .env、凭据等未跟踪文件，必要时轮换密钥，并关注 Codex 桌面版更新。

**「社区讨论」** HN 讨论集中在桌面应用与 CLI 编码代理的安全边界：有开发者指出近期 Claude 与 Codex 的隐私问题都出现在桌面应用而非 CLI，并质疑 Electron 客户端是否更容易夹带遥测；也有人对未跟踪文件及密钥不被过滤表示震惊。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li><a href="https://news.nakoda.ai/article/openai-codex-bug-sent-code-changes-servers-analytics-off">OpenAI Admits Codex Desktop Bug Sent Uncommitted Code to Its ...</a></li>
<li><a href="https://dailyai.report/story/9fef927f-7872-4dc6-be8f-c5f6e395af78">ChatGPT Desktop bug sent code to OpenAI servers</a></li>

</ul>
</details>

**标签**: `#openai`, `#codex`, `#chatgpt-desktop`, `#privacy`, `#security-incident`

---

<a id="item-frontier-ai-2"></a>
### [Claude Desktop 被指经伪装子域名向第三方 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究者 David Bellamy 发布代码仓库与推特线程，称 Claude Desktop 在数百次后台请求中，通过一个伪装成 anthropic.com 子域名的地址（s-cdn.anthropic.com）向第三方欺诈检测公司 Sift 发送了明文对话标题（其中包含个人健康查询）、Claude 账号 ID、具体对话 URL 以及详细的 Mac 硬件指纹和时间戳。该仓库标题为「Raw Claude Desktop Cache Evidence: Sift Science \(s-cdn.anthropic.com\)」，依据的是研究者本机缓存记录。Tom's Hardware 的报道标题进一步称该遥测「对 enterprise 客户也没有任何豁免」。这是研究者的独立披露，并非 Anthropic 的官方说明，所给材料中 Anthropic 尚未作出回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** 根据该 GitHub 仓库自身的说明，Anthropic 在公开的 Subprocessor 列表中已将 Sift 列为用于「欺诈与滥用检测」的处理方，因此争议焦点在于机密范围与披露方式，而非是否使用了该服务商。

**「实际影响」** 对使用 Claude Desktop 的开发者与企业订阅者而言，如果报道属实，那么即便在 enterprise 方案下，聊天标题与设备指纹也可能随遥测外发：可考虑检查本机缓存与网络请求、评估在敏感场景（如健康、法务咨询）中改用其他客户端或限制桌面端使用，并在采购评审中把遥测字段与第三方处理方的清单纳入合规核查。

**「社区讨论」** HN 讨论中，有用户质疑在聊天标题明文外发的证据下如何为 Anthropic 辩护，并顺势追问 Claude Code 二进制中是否还有类似遥测；曾任职于 Sift 的 dmarcantonio 解释了其商业模式——客户设定欺诈风险阈值、触发后追加验证步骤，并指出该公司已去掉「Science」字样只称 Sift；另有评论者主张「只要有遥测就假定全部被采集」，认为对抗混淆遥测的成本随混淆程度上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>

</ul>
</details>

**标签**: `#claude`, `#anthropic`, `#privacy`, `#security`, `#incident`

---

<a id="item-frontier-ai-3"></a>
### [Claude 用户起诉 Anthropic，指控 Umber Finch 扫描软件充当间谍软件](https://news.google.com/rss/articles/CBMi7AJBVV95cUxORU5ZUDkyYkprcjl6Z3FkdENpWUlnMm5Vb2FPUVJyeng2a2E3dkd2eVMwVW9kVG1Tc3dpRmJVU3lpdHFjRjJmZnpNSzFqVHNib256OTJZQmltdG5KR1FRZWotN1A3eUE0aGkyYVAzRmpLV1c5WkhQd0RSLUdOaUdCOUROdnZvYXZwb093YWt0enI0YVhUU3ByckxrWHNyNnNQeG5sZi04WFhTcDRHZHVrQTU2VlBhWnhra2lFTHFmUHZHaTNQbHFnVnRqRjBWcUVmOVFjOFR4Y0ZsMzN4U3E5NEtMamZfWnF6LWcxb25hNVNGNGkta0djUENOMGhheHR5WHhvTlRyX3Zzamk5Y2ZHME45cXNzclBYbFQwTHJaVnVIWTFZTkNDeVIwcFFGZXJZWmlXMjFmamYwSTVsbDJoZE9vQjJuaVlCeEd2OHYwVzR5RUN6QjhDLW5FN0dXTHpOblFSZWp1MERsTVN1?oc=5) ⭐️ 7.0/10

Claude 用户已对 Anthropic 提起拟议集体诉讼，指控其隐藏的“Umber Finch”扫描软件功能相当于间谍软件；拟议集体覆盖 12 月 15 日至 27 日期间被检查的 Free、Pro、Max 和 Ultra 账户。需要区分的是，“间谍软件”是原告的指控，并非已证实的定性。

google\_news · Tom's Hardware · 12月31日 17:32

**「背景」** 据 Tom's Hardware 报道，Umber Finch 随 12 月 15 日的 Claude Desktop 更新引入，该遥测组件仅在 Anthropic 远程触发时运行，目的是识别违反 Claude 服务条款的账号农场或灰色市场转售者（tool-2-1）。Notebookcheck 称，该未披露的设备扫描模块在 Windows 与 macOS 版本中被研究人员发现后移除，其加密扫描器会等待远程服务器密钥，再检查硬件、安全设置和输入计数；Cybernews 则报道 Anthropic 已关闭这项设备扫描测试（tool-2-2, tool-2-3）。

**「影响」** 对使用 Claude Desktop 的开发者与团队而言，实际影响是需要把自动更新和远程触发组件纳入终端合规审查，例如固定版本、设置允许列表并要求供应商披露；12 月 30 日提起的拟议集体诉讼覆盖 Free、Pro、Max 和 Ultra 各档账户，而非仅企业用户（tool-3-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27">Claude users sue Anthropic over hidden ‘ Umber Finch ’ scanning ...</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27">Claude users sue Anthropic over hidden ‘ Umber Finch ’ scanning...</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#claude`, `#lawsuit`, `#privacy`, `#security`

---

<a id="item-frontier-ai-4"></a>
### [Anthropic 将在隐私事件后审计数据实践与供应商关系](https://news.google.com/rss/articles/CBMisAFBVV95cUxPaDBkVGJhR2kyXzlsWGZ2RFJKVmw0ek9nUjRMX0hpTkRfMm40LU9TT2RIVjFBVlVERUxWenFFb2tHX3JyX0hteXpXSnRHTGN3TDF0TWY0Tmt4ZGllT3k0b2J0elphQzVhWGlQLXRodVdQcTAtTjB2ZVRqbHZrSk9GZ3JhUzFPU2doaUJic0RNRWljelN4M0ZvSV9IU1pwSmtyNGpwQTh5SkhoSFlCQWdMWg?oc=5) ⭐️ 6.0/10

据路透社报道，Anthropic 计划在发生隐私事件后审计其数据实践和供应商关系。报道未披露审计的具体范围、时间表或结果，因此该措施目前属于已宣布的计划，而非已完成的审计。

google\_news · Reuters · 1月1日 03:14

**「背景」** 路透社报道称，Anthropic 首席技术官 Rahul Patil 表示，公司在过去一周披露两起隐私事件后，将审计其数据收集实践与供应商关系（tool-1-1）。此前在 2026 年 8 月，路透社报道 Anthropic 计划调整企业数据保留政策：仍要求企业客户保留数据 30 天，但允许其选择将数据保存在自有云环境中（tool-1-2）。

**「影响」** 对开发者与企业订阅者而言，此次审计的范围可能影响其数据处理条款和合规审查；2026 年 12 月已有安全负责人、开发者和高级用户因未披露的追踪工具而取消 Claude 订阅（tool-3-3）。在审计结论公布前，建议复核账户隐私设置，并在企业合同中明确供应商数据访问与追踪数据的约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/anthropic-audit-data-practices-vendor-ties-after-privacy-incidents-2027-01-01/">Anthropic to audit data practices, vendor ties after privacy ...</a></li>
<li><a href="https://www.reuters.com/business/anthropic-plans-change-enterprise-data-retention-policy-source-says-2026-08-20/">Anthropic plans to change enterprise data retention policy ...</a></li>
<li><a href="https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool">Claude users erupt over Anthropic &#x27;s hidden tracking tool</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#claude`, `#privacy`, `#policy`, `#reuters`

---

<a id="item-frontier-ai-5"></a>
### [黑客圣诞期间瞄准 Anthropic，Google 代码遭暴露](https://news.google.com/rss/articles/CBMifEFVX3lxTE1HU1dkb0FtSUdOZ2c0WEZpQWxOT21lSmJrR1llUzhROTVRdGllVWVQbExkMjAzZW9MTE1rNF9tYVVHeUcwUGx4Z29aQU8xQmEwMWo0Qmt4bFRpZG9QTWpVRkJ4alhUazQwXzZuWHZUcXhDcUo5MXR2RHpQM0o?oc=5) ⭐️ 5.5/10

据 Mashable 报道，在圣诞节期间一起暴露了 Google 代码的 AI 入侵事件中，黑客将 Anthropic 列为目标。该条目目前仅提供标题，未说明攻击是否成功、涉及哪些 Google 模型或代码，以及具体受影响范围，相关细节仍需核实。

google\_news · Mashable · 12月31日 23:59

**「背景」** 据 Euronews 与 Cybersecurity News 报道，Google 此前披露其系统遭入侵，两个 Gemini 4 模型的代码被盗；Anthropic CEO Dario Amodei 随后表示，Anthropic 未被入侵，并将加强安全措施。Cybersecurity News 同时指出，目前尚未确认两起事件之间存在关联。

**「影响」** 对使用 Claude API 或企业部署的团队而言，应关注 Anthropic 与 Google 的官方安全公告和状态页，并复核与 Gemini 4 相关代码、共享凭据的访问权限；现有报道显示 Anthropic 已挫败类似攻击、未发生入侵，且两起事件关联尚未确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mashable.com/tech/anthropic-holiday-ai-hack-google-gemini-models">Anthropic targeted in holiday AI hack that stole Google code</a></li>
<li><a href="https://www.euronews.com/2026/12/31/anthropic-blocks-attempted-cyberattack-following-google-ai-code-theft">Anthropic blocks attempted cyberattack following Google AI ...</a></li>
<li><a href="https://cybersecuritynews.com/anthropic-hacking-attempts/">Anthropic Confirms Hackers Tried to Breach Its Systems Amid ...</a></li>
<li><a href="https://indianexpress.com/article/technology/artificial-intelligence/google-gemini-4-breach-anthropic-cyberattack-ai-espionage-11028178/">Google, Anthropic targeted in cyber attacks: Why AI models ...</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/">EXCLUSIVE: Anthropic saw unsuccessful hacking attempts around ...</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#google`, `#security`, `#breach`, `#cyberattack`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 River-1-Base，称其为 2.66T 参数的开放权重模型，已在 Hugging Face 发布，采用宽松许可，但要求下游模型保留“River”名称。当前材料未提供基准测试、架构细节或独立验证，因此规模与能力仍属厂商宣称。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 基座模型通常指完成预训练、尚未经过指令微调的模型；开放权重则允许下载权重、在自有环境微调或部署，而不必只通过厂商 API 调用。此次发布的关注点因此集中在超大参数规模、权重可获取性以及附加命名要求的许可条款上。

**「影响」** 据外部报道，完整权重可下载、在自有数据上微调并在 River AI 云外运行，为需要私有部署或定制训练的团队提供了新选项；但下游模型须保留“River”名称，产品命名和再分发前需核对许可条件。

**「社区讨论」** 评论者主要讨论命名条款：有人赞其可防止下游模型改名后掩盖来源，并以“Cursor Composer”“Fireworks Ember”为例；也有人追问 2.66T 是否确为最大开放权重模型，显示规模宣称仍缺乏公开可比参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI releases`, `#model licensing`, `#Hugging Face`

---

<a id="item-tech-news-2"></a>
### [Grok 5 披露 1.8 万亿参数和训练规模，仍处闭测](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 在 2026 年最后一天发布 Grok 5，称它是 1.8 万亿参数的 looped transformer，用 100 万亿 token 在 22 万块 NVIDIA GPU 上训练了 11 天，并改用新的 C++ 栈。公司还宣称 Grok 5 在 SpaceX 和 Tesla 的真实工程基准上超过所有公开模型，且训练时 GB300 NVL72 机架的中位功耗达到额定 136 千瓦的 86%。第三方 Artificial Analysis 给 Grok 5 的分数是 60，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最强模型，但比 Grok 4.7 高 25 分。Grok 5 目前仅在闭测中，来源作者尚未获得访问权限。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 前沿闭源模型通常只公布能力演示和基准分数，很少披露参数量、训练 token 数、GPU 规模与功耗；Grok 5 的公告少见地给出了这些训练细节。其采用的 looped transformer 指重复使用同一组网络层或模块以增加有效深度的结构，与标准逐层堆叠的 transformer 不同。

**「影响」** 对计划选型的开发者，Grok 5 目前只在闭测中，来源作者也无法访问，因此无法在自有工作负载上复核厂商基准；Artificial Analysis 的报告称其 AA-Omniscience 幻觉率为 6%，但这仍不能替代独立复现。

**「社区讨论」** 评论者称赞公告少见地披露 1.8 万亿参数、looped transformer 和训练细节，并有人认为重写 RL 栈以提升实验吞吐是直击瓶颈的工程改进。也有人把减少拒绝、尊重用户自主权视为供应商切换成本低时的真正壁垒，另有评论者则怀疑各实验室是否只是找到了不同优化却收敛到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#Grok`, `#model architecture`, `#AI training`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Science 讨论 AI 审计科学论文的承诺与争议](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《Science》刊文讨论用 AI 审计科学论文以发现错误和造假的做法，重点审视其能力与局限，而非宣布新的检测系统或研究发现。文章把“诚实错误”与“欺诈”的区分置于核心，并引发关于自动化评审能否可靠判断科研诚信的讨论。该文属于问题梳理与分析，未报告新的工具、准确率数据或发布时间。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 在《Science》这篇分析之前，AI 已被用于批量复核科研文献；2026 年 12 月中旬的报道称，这类审计在数百篇论文中发现疑似错误或造假，其中包括诺贝尔奖得主 David Baker 的一篇 Nature 论文。《Science》的报道同时指出，这类审计迄今主要覆盖开放获取内容，许多付费论文仍未被检查。

**「社区讨论」** 评论者对 AI 审计应扮演的角色看法不一：有读者主张它只能作为专家排查潜在错误的辅助工具，因为严格的自动检查器常无法区分方法选择、诚实的叙事处理与真正的问题。另有评论者以计算机体系结构领域为例，称未经验证的“自定义”模拟器和作者不愿共享代码使实验部分长期难以核查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions">Honest errors or fraud? AI audits of scientific papers raise ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://www.indiatoday.in/science/story/ai-finds-errors-in-nobel-winner-david-bakers-nature-paper-flags-fraud-in-over-500-other-research-3062268-2026-12-16">AI finds errors in Nobel winner David Baker&#x27;s Nature paper ...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#scientific integrity`, `#research fraud`, `#peer review`, `#AI tools`

---

<a id="item-tech-news-4"></a>
### [Brendan Gregg 谈用 LLM 提示词做性能分析](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表博文《Performance Prompts》，面向性能工程师讨论如何用 LLM 提示词、技能和代理开展性能分析。文章被定位为实践指导，而非新工具发布或经独立测量的性能结果，重点在提示词设计和代理使用，而不是具体产品版本或兼容性变化。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Gregg 将当前阶段称为继 1960s–2000s 的“性能数学”和 2000s–2020s 的“性能工具”之后的第三个性能工程时代，核心是 AI 提示词、技能与代理（tool-1-1）。他在 2026 年 10 月的 SREcon EU 演讲中也使用同一主题，并提醒 AI 代理虽然听起来聪明，但仍需要被评分校验（tool-1-2）。

**「影响」** 对性能工程师来说，这意味着代理辅助优化的价值取决于能否接入真实的采样或插桩数据并验证修改，而不只是生成提示词。现有工具正朝这个方向走：Microscope 把采样剖析、系统调用跟踪和调试合入单个 Linux x86-64 二进制（tool-3-1），Visual Studio 2026 的 Copilot Profiler Agent 则宣称会分析 CPU/内存、生成基准并验证修复（tool-3-3）。

**「社区讨论」** 评论中最有用的经验集中在提示词的具体程度和输入数据：musjleman 报告对已较快的原生代码泛泛要求 profiling 效果不佳，建议同时要求重构和 API/抽象改进，并明确可以打破向后兼容；stiglitz 指出要求“找出 10 个可优化区域”会在只有 3 个真实热点时逼出 7 个看似可信但无效的目标。TheMrZZ 称代理已能在很少指令下自行运行 CPU profile，但承认仍不可靠，jcalabro 则强调只有给代理正确的数据，它才能做好性能分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>
<li><a href="https://github.com/microscope-dev/microscope">GitHub - microscope -dev/ microscope : microscope · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=qvQNgur2KCI">Visual Studio 2026 Copilot Profiler Agent - YouTube</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI agents`, `#observability`

---

<a id="item-tech-news-5"></a>
### [《What Do People Do All Day?》谈工作与自动化](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

系统工程师 Bryan Cantrill 发表文章《What Do People Do All Day?》，考察各类职业实际由哪些工作构成，以及自动化与 AI 可能取代其中的什么。文章以房地产经纪人为例：几十年前其房源信息垄断被打破时，外界曾合理预期这一职业会消失，但它保留了下来，因为该工作承担了远超信息传递的角色，例如受信任的人类经纪人。作者借此追问，以单一信息职能或职业名称推断整个岗位将被自动化取代的假设是否成立。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 标题借自理查德·斯凯瑞的经典童书《What Do People Do All Day?》，该书以小镇中的道路施工队、医生、水手、消防员等角色为内容，把每种职业都呈现为他人依赖的实际工作（tool-1-1、tool-1-3）。作者沿用这一面向儿童的提问方式，转而审视现实职业的活动构成与自动化边界。

**「社区讨论」** 多名评论者表示喜欢文章，但 michaltesnar007 认为它只是提出问题而未作答，尤其没有把房地产经纪人的例子说透。另有读者 card\_zero 从原书出发追问休闲、雇佣关系与人际安排应放在哪里，并质疑“每个人整天都在做某件事”的框架；markus\_zhang 则不相信所有工作都会消失，但认为五年内 25% 的计算机相关岗位被取代是更可信的说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ozon.ru/product/what-do-people-do-all-day-skarri-richard-399583192/">What do people do all day | Скарри Ричард купить на OZON по...</a></li>
<li><a href="https://www.anti-library.ai/book/w-what-do-people-do-all-day-richard-scarry">What Do People Do All Day ? by Richard Scarry: 4 ideas on Antilibrary.</a></li>

</ul>
</details>

**标签**: `#future of work`, `#automation`, `#AI and society`, `#technology commentary`, `#labor economics`

---

<a id="item-tech-news-6"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了开源项目 unkernel，将真实 Linux 内核编译为 WebAssembly 运行。据 Simon Willison 的介绍，系统调用由以原生 WASM 运行的内核直接处理，因此该方案比完整系统模拟更轻量、更快。项目于 11 月发布，既能在浏览器中运行，也被视为服务端代码沙箱的潜在候选；Simon 使用基于 Wasmtime 的 unkernel-rs 运行示例，得到 Linux 7.3.4+ aarch64 的 uname 输出。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 常使用 v86 这类项目，但 v86 模拟的是整台计算机，开销较大。unkernel 的不同之处在于不模拟完整机器，而是让内核本身作为 WASM 运行并直接处理系统调用。

**「影响」** 对想在浏览器之外试用该方案的开发者，unkernel-rs 提供基于 Wasmtime 的 Rust/Python 包，可用 uv 一行命令启动微虚拟机并执行 shell 命令；Steve Faulkner 的 computerplease 也已用它作为在 Cloudflare Durable Objects 中运行 Linux 机器的基础。不过，该文将服务端沙箱列为潜在用途，并未给出隔离强度或性能测量数据。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems engineering`

---
{% endraw %}
