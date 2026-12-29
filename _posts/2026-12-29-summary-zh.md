---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 45 条内容中筛选出 12 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [Anthropic 移除 Claude Desktop 欺诈防范测试并删除数据](#item-frontier-ai-1) ⭐️ 8.0/10
2. [OpenAI Codex Cloud 支持免 Xcode 实时预览 iPhone 应用](#item-frontier-ai-2) ⭐️ 8.0/10
3. [OpenAI 称 ChatGPT 能耗与水耗因请求而异](#item-frontier-ai-3) ⭐️ 6.5/10

**科技新闻**
1. [Ansible Galaxy 官方仓库据报遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [CCC 演讲：Starlink 用户终端破解与披露](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 因缺乏资助据报停止维护](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenSSH 10.7 发布：大量修复并回应古典密码不确定性](#item-tech-news-4) ⭐️ 8.0/10
5. [Claymation：用 Three.js 在浏览器中制作黏土定格动画](#item-tech-news-5) ⭐️ 7.0/10
6. [莫里斯蠕虫源代码 38 年后被找回](#item-tech-news-6) ⭐️ 7.0/10
7. [中国《人工智能法（草案）》提请人大常委会初次审议](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的首日支持与优化实测](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：高效可靠的跨硬件 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [Anthropic 移除 Claude Desktop 欺诈防范测试并删除数据](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 在官方支持文档中宣布，正在移除 Claude Desktop 中一项欺诈防范测试；该测试于 12 月 15 日至 27 日运行，覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户，公司同时表示正在删除测试期间收集的数据。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** 据外部报道，该组件名为 Umber Finch，是打包在 Claude Desktop 中的隐藏遥测模块，可生成包含 136 个字段的报告，涉及硬件标识符、TPM 与 Secure Boot 状态、代理和端口数据以及键盘/鼠标输入计数；Addy Osmani 称其是用于识别账户农场和转售者的测试，但公司当时未说明实际收集了哪些数据以及如何收集。相关文件已从 12 月 28 日发布的 20.3155.2 和 19.39161.8 版本中消失，但仍存在于 20.3155.1。

**「影响」** 对使用 Claude Desktop 的订阅者来说，关键在于终端数据采集的合规边界：在 Anthropic 给出删除完成和范围确认前，处理敏感代码或受监管数据的团队应限制该客户端在受管设备上的运行，或将其隔离到独立环境。

**「社区讨论」** HN 讨论中，批评者指出 Anthropic 没有道歉或承认不当行为，认为撤下测试是因为被外界发现；多人还强调“不到 10%”仍是很大范围，并质疑未在隐私政策中披露以及测试收集范围超出预期，有用户表示将取消订阅。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop’s hidden device check</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**标签**: `#claude`, `#anthropic`, `#claude-desktop`, `#privacy`, `#security`

---

<a id="item-frontier-ai-2"></a>
### [OpenAI Codex Cloud 支持免 Xcode 实时预览 iPhone 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers 宣布，Codex Cloud 现可在桌面端或移动端直接构建并实时预览 iPhone 应用：用户在聊天旁描述应用需求即可交互预览并持续迭代，无需配置 Xcode。官方帖文未列出可用套餐、地区或发布渠道限制。

twitter · OpenAI Developers · 12月28日 18:38

**「背景」** 此前在 iPhone、iPad 上构建和预览原生应用通常依赖 Xcode 与 Mac 环境，此次更新将部分开发与预览流程搬到 Codex Cloud，以降低设备门槛（tool-2-1、tool-2-2）。据第三方页面介绍，预览支持 iPhone 和 iPad 应用开发，ChatGPT Plus、Pro 或 Business 用户可在 Codex 中选择云端环境使用（tool-2-3）。

**「影响」** 对独立开发者和小团队而言，可在手机上快速验证 UI 想法并即时修改，适合外出时做原型；但涉及完整原生调试、签名或发布流程时，仍需确认云端预览能否覆盖相应环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://teapawt.org/OpenAIDevs/status/2137619257206976604">OpenAI Developers (@OpenAIDevs): &quot;You can now build and preview ...</a></li>

</ul>
</details>

**标签**: `#openai`, `#codex`, `#codex-cloud`, `#ios`, `#ai-coding`

---

<a id="item-frontier-ai-3"></a>
### [OpenAI 称 ChatGPT 能耗与水耗因请求而异](https://news.google.com/rss/articles/CBMirAFBVV95cUxQb0d6M1gyeGFLYnB5X0hhUEduWjBOSVNlV2ozRXNUeEJTSzhCMEJqaDRDOFdfTzJXcFhPSzd5UGZEM1Q3cUVNVHY2X2tPRVZQcWhBQnRFT2w2NU5RWXVjUDNlYkZzNG9VLXhPUFY2TUI4cTFROHVFNFl3bDd5SDV4Y3JKMUNXM1pMUVJsWFpabkl3VmVnMUVDVFdLRWdQMEVqOUpNM0I3blVUNWZJ0gGyAUFVX3lxTE9mZ1pkWDBaV05MSUg0N0JqbFlrVzN2YkVNT3hZNVdLRGY2ZnNNRUpUMElwZk5vTi1BNnl5SzhsZzJNaU5QTjc4NUZPSGt5V0owTzFCaWtXdzBkNjIta2tJeGlwMWV1TWVJSmdLdFVid0VpZzhrOExTcnBmT2tRMlpOZ04zRzdvaG1WQm1kZkV4NDBZMFVmR0t3cFY0VDVQQ1ZvZ0wxLVJzZHQ4Z2lfT2JLNXc?oc=5) ⭐️ 6.5/10

ABC News 报道，OpenAI 表示 ChatGPT 回答问题时消耗的能源和水会因请求内容不同而大幅变化，并未给出单一固定值。该报道目前只提供了这一结论，未在可用内容中列出具体电量、水量或测算方法。

google\_news · ABC News - Breaking News, Latest News and Videos · 12月28日 20:56

**「背景」** 此前，OpenAI 于 2026 年 12 月 9 日公布了 ChatGPT 和 Codex 按请求统计的电力、水与碳排放数据：2026 年 7 月中位请求耗电 0.33 Wh，2026 年 3 月至 7 月平均能耗下降 27%。有报道还称 ChatGPT 单次查询用水约 0.002 mL，同时指出中位数与平均值差距较大，且部分类别未纳入统计。

**「影响」** 对需要做碳核算或可持续性披露的开发者来说，应按请求类型和任务规模估算 ChatGPT 的能耗与水耗，而不是只引用一个“每次查询”固定值；引用公开数据时也要区分中位数与平均值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.codewithkarani.com/blog/chatgpt-energy-water-per-query-openai-figures">ChatGPT energy and water per query: what OpenAI &#x27;s new figures ...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-chatgpt-energy-data-center-water-consumption">OpenAI addresses data center concerns, reveals 0.002 mL water use</a></li>
<li><a href="https://www.purist.online/pages/news/openais-chatgpt-energy-and-water-figures-per-query">OpenAI &#x27;s ChatGPT energy and water figures , per query</a></li>

</ul>
</details>

**标签**: `#openai`, `#chatgpt`, `#sustainability`, `#energy`, `#policy`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库据报遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据该帖及其分析摘要，Ansible 官方 Galaxy 仓库据报发生重大入侵，影响到自 12 月 7 日以来下载的集合（collections），相关用户应尽快进行完整性检查。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 集合的公共仓库。Lava Security 称于 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵 Galaxy 的生产基础设施，并于同日向 Red Hat 报告，Galaxy 此后一直离线。StepSecurity 则称入侵始于 12 月 7 日，并称已恢复出攻击者上传的、针对 Galaxy 凭据和用户 GitHub OAuth 令牌的内容。

**「影响」** Lava 建议使用构建时保存的原始文件核对已下载集合的完整性，因为重新下载只能看到 Galaxy 当前提供的内容；若保留了归档，应将归档的 SHA-256 校验和与批准发布时记录的校验和进行比对。

**「社区讨论」** 评论中，andreashaerter 表示原先把如何检查已安装集合和角色及其版本、路径、来源和日期的说明已失效，因而将相同内容转发到了 Ansible 论坛；devsda 表示考虑把自托管服务移到 VPN 后，frostbyte64 则认为包管理仓库目前风险最高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.codewithkarani.com/blog/ansible-galaxy-breach-offline-check-collections-since-7-december">Ansible Galaxy breach: registry offline, check collections ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible-galaxy`, `#open-source-security`, `#security-incident`, `#package-registry`

---

<a id="item-tech-news-2"></a>
### [CCC 演讲：Starlink 用户终端破解与披露](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

一场 CCC 演讲讨论了对 Starlink 用户终端的破解，并介绍漏洞披露后的厂商响应与安全加固。演讲条目未提供完整技术分析，但评论者援引录音称，SpaceX 在同一天修复了 TFTP 守护进程，支付 10 万美元并邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余软件栈。上述修复和奖励细节来自社区转述，尚不能视为独立验证的完整结论。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（常称 Dish）是接入卫星星座的入口，SpaceX 使用带硬件支持客户端凭据的 mTLS 来阻止未授权设备连接。

**「影响」** 若评论所述的同日 TFTP 修复和 PAC、MDWE、seccomp 加固属实，Starlink 终端用户可更快获得针对外围守护进程的修复，嵌入式安全研究者也可据此评估该厂商的漏洞响应流程；但现有材料只有演讲条目和社区转述，尚缺少可独立核验的漏洞细节、补丁版本与影响范围。

**「社区讨论」** 有评论者称赞 SpaceX 在报告当天完成修复、支付 10 万美元并请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余软件栈，并将其与多数 IoT 和路由器厂商拖延回复形成对比。另一名评论者则质疑为何先向 SpaceX 而不是乌克兰方面披露，还有评论指出视频约 34:30 处提到 TFTP 守护进程在同一个日历日内被修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#embedded security`, `#hardware hacking`, `#vulnerability disclosure`, `#SpaceX`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 因缺乏资助据报停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据报，Linux man-pages 项目因缺乏资助已停止维护，影响依赖这些手册页查询 Linux 接口和命令行为的开发者与发行版。报道未说明停止维护的生效日期、替代维护者或现有文档的后续处置安排。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** man page 是 Unix 和类 Unix 系统常见的软件文档形式，通常用于查阅命令、系统调用及行为说明。Linux man-pages 项目长期提供这类手册页，公开资料显示 Michael Kerrisk 在 2004 年至 2021 年间担任维护者。

**「影响」** 若停止维护属实，Linux man-pages 将不再随内核、系统调用和工具链变更同步更新，依赖它核对接口语义的开发者可能需要转而依赖发行版文档或其他维护来源。

**「社区讨论」** 评论区中，wqtz 认为技术写作岗位受 AI 冲击最重，并称不少从业者已被裁撤，质疑“AI 能做”是否足以填补空缺；NordSteve 则报告，让 Claude 为改动批量生成文档会产生有用信息、错误内容和过度解释的混合结果，仍需大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#open source`, `#Linux`, `#documentation`, `#maintainership`, `#funding`

---

<a id="item-tech-news-4"></a>
### [OpenSSH 10.7 发布：大量修复并回应古典密码不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布，发布说明称其包含“空前数量”的缺陷修复，其中一些具有安全影响；从 10.6 到 10.7 的 2.5 个月内提交的改动比整个 2025 年还多。发布说明还把该版本描述为 OpenSSH 对古典密码、尤其是有限域密码和 256 位素域椭圆曲线密码日益增长的不确定性作出的初步回应。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码（PQC）通常指目前被认为可能抵抗量子计算攻击、但尚未被证明的公钥算法。一篇针对该版本的解读还称，OpenSSH 10.7 将 ECDSA P-384 设为默认密钥类型并加入后量子签名选项，这与发布说明提到的古典密码不确定性相呼应。

**「影响」** 对计划评估后量子 SSH 的团队来说，Ubuntu 24.04 LTS 的后量子密码 PPA 仍是早期开放测试预览，公开介绍目前强调混合 TLS 1.3 密钥交换，而不是可直接用于生产的完整后量子 SSH 栈。升级或试用前应核对发行版实际提供的 OpenSSH 软件包和测试范围，避免把 10.7 的初步密码学调整等同于生产就绪的后量子支持。

**「社区讨论」** 评论者欢迎在 SSH 层最终移除压缩，认为这符合关注点分离并减少密码学风险；也有人贴出 Ubuntu 后量子 PPA，提到其中的 openssh-pq 软件包当前为 10.6p2，并询问是否存在可精简的最小现代协议子集。另有讨论担心回归 ECDSA 是否会让 nonce 复用问题重现，虽然有人判断 Linux 对启动时 urandom 初始化的修复降低了风险，但仍询问是否需要 virtio-rng 等运维指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://discourse.ubuntu.com/t/early-preview-post-quantum-cryptography-ppa-for-ubuntu-24-04-lts-noble/93084">Early preview: Post - quantum cryptography PPA for Ubuntu 24 . 04 ...</a></li>
<li><a href="https://hn.today/s/pq-cryptography-ppa-for-ubuntu-24-04">PQ Cryptography PPA for Ubuntu 24 . 04 · hn.today</a></li>
<li><a href="https://eraquantum.ai/en/radar/2026-12-14-ubuntu-24-04-post-quantum-cryptography-ppa/">Ubuntu 24 . 04 LTS trials post - quantum cryptography : Canonical...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum cryptography`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Claymation：用 Three.js 在浏览器中制作黏土定格动画](https://github.com/fournarin/claymation) ⭐️ 7.0/10

开源项目 fournarin/claymation 已在 GitHub 发布，它用 Three.js 在浏览器中提供黏土定格风格的 3D 动画制作方式，用户直接绘制即可生成动画。该项目在 Hacker News 上获得约 720 分、121 条评论，讨论主要围绕绘制界面的使用体验与成片观感展开。反馈中既有对成片“过于完美”、缺少手工材料差异的批评，也有针对 recipe.js 位打包实现的具体技术意见。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 根据项目主页与 GitHub 说明，claymation 以 AI 代理技能（agent skill）的形式分发：用户安装后描述场景，Claude Code、Codex 或 Cursor 等编程代理会将其写成 Three.js 场景并渲染为 MP4，所有形状都由代码生成，既不下载外部模型，也不使用视频 AI。GitHub 上的示例（如蜗牛）由代理仅凭一句提示词、经过约五轮渲染与修正完成。

**「影响」** 对希望制作黏土定格风格动画的开发者而言，这一流程无需外部 3D 资产或视频生成模型即可出片，但场景由编程代理生成，最终画面取决于所产出的 Three.js 代码。社区评论还指出，recipe.js 的表面标记调用 pair\(p\[2\], 0\)，在每个样本上浪费了本已把 x/y 坐标打包成 24 位对的格式中的 12 位，说明性能优化仍有明确空间。

**「社区讨论」** bensyverson 表示，撇开 AI 与编码助手不谈，黏土绘制界面的交互体验非常令人愉悦；amadeusw 则称孩子很喜欢，觉得它不暴力，玩完后还去捏了真黏土。AntonyGarand 认为成片更像“带黏土风格的定格动画”而非真正的黏土动画，一切过于完美，缺少人类逐帧制作会带来的材料差异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin/claymation: Draw something and it comes ...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://github.com/fournarin/claymation/tree/main">GitHub - fournarin/claymation: An agent skill that makes stop ...</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#WebGL`, `#3D graphics`, `#creative coding`, `#open source`

---

<a id="item-tech-news-6"></a>
### [莫里斯蠕虫源代码 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

StratosphereIPS 博客的一篇调查文章称，在 1988 年莫里斯蠕虫事件 38 年后，已找回该蠕虫的原始源代码。文章作者称，他从当年的报告和论文入手，整理出 30 多名与蠕虫分析有关的人并逐一联系。一名评论者贴出了 archive.org 上名为“morris\_worm\_source\_code\_release”的条目，社区则对档案来源、作者未联系蠕虫作者以及报道过程提出疑问。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日出现，是一种自我复制的程序，感染运行 4.2 和 4.3 版伯克利 UNIX 的 VAX 计算机和 SUN-3 工作站。

**「社区讨论」** 有评论者指出，在作者列出的 30 多名与蠕虫分析有关的人中，蠕虫作者罗伯特·莫里斯明显不在其中，并追问作者是否联系过他；另一人则问，作者是否曾向美国联邦机构提交《信息自由法》申请。还有人追问作者从谁那里取得档案，以及为何文章称他“无权”透露来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Morris Worm`, `#cybersecurity history`, `#malware analysis`, `#source code recovery`, `#internet history`

---

<a id="item-tech-news-7"></a>
### [中国《人工智能法（草案）》提请人大常委会初次审议](https://aihot.news/daily/2026-12-29) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条，被定位为人工智能领域的基础性、综合性立法。草案从发展、治理和国际合作等方面作出规定，拟建立人工智能协调机制、分级分类治理机制和全生命周期安全风险防治体系，并就关键人工智能治理和安全责任作出规定，同时为各行业应用预留制度空间。该日报还收录了 Sand.ai 开源 482B 参数视频生成基座模型 MAGI-2、蚂蚁数科发布 0.8B 文档 OCR 模型 DT-OCR-1.0，以及 Codex Cloud 支持在 iPhone 上构建并预览 iOS 应用等简讯。

rss · AIHOT 日报 · 12月29日 00:00

**「背景」** 按中国立法程序，草案提请全国人大常委会初次审议只是进入审议阶段，之后通常还需经过修改、后续审议和表决，才能成为正式法律。官方转载的新华社报道称，草案立足人工智能发展形势、国内治理需求和全球治理能力建设，强调自主创新、应用牵引、生态协同、开放共赢，表明其定位是跨领域的综合性立法。

**「影响」** 在草案通过前，中国人工智能合规仍主要依赖数据合规、算法合规、网络安全和伦理等多层级规范，尚无单一人工智能法律生效。若草案最终按现有框架通过，在中国提供或部署人工智能的组织将需要按风险分级分类落实全生命周期风险防治，并承担关键人工智能治理和安全责任；目前处于初审阶段，具体义务仍可能调整，企业应跟踪后续审议及配套规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://legalinfo.moj.gov.cn/pub/sfbzhfx/zhfxfzzx/fzzxyw/202612/t20261228_543518.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议_智慧普法...</a></li>
<li><a href="https://inferensys.com/ai-governance/frameworks/asia-pacific-ai-laws-and-frameworks/china-ai-regulations/comprehensive-ai-law-status">Is China drafting a comprehensive AI law ? | Inference Systems</a></li>
<li><a href="https://law.asia/china-ai-regulations-legislation-compliance-future-prospects/">Shape of China ’s AI regulations and prospects | Law .asia</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI policy`, `#open-source models`, `#developer tools`, `#industry news`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的首日支持与优化实测](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 482B 参数的 MoE 扩散 Transformer，可联合生成视频与立体声；其 16 个路由头、长视频序列和权重规模，使多卡部署同时受显存、通信与延迟制约。

**「方案」** vLLM-Omni 按路由头分片专家：8 路 Ulysses 下每卡持有 2 个头及 512 个专家，两次 all-to-all 仅交换每头 512 维向量。8×B300 同一咖啡厅提示词上，FlashInfer 路由专家从 BF16 换为 NVFP4 使峰值显存 173.42→89.41 GiB，耗时 113.36→111.58 秒；作者强调仅单次计时，不能认定稳定加速，且 BF16/MXFP8/NVFP4 相对原生 BF16 的 RGB 平均绝对误差为 1.44/2.37/7.23。Sol-Attn 用块摘要近似视频注意力、对音频/文本/参考保持稠密，93,795 token 随机输入算子测试在 RTX PRO 6000/5090 达 3.55×/3.31×；H100 上计算变快使 6.25% 预取未及时完成，但 4 秒请求服务时间由 62.16 降至 39.81 秒。B200 将驻留层从 8 增至 22 虽减少 43.6% 每步流量，40 层计算只省 16.9 ms，初始拷贝却多约 609 ms。离线优化把 8/4 张 B300 的请求中位均值从 131.12/306.87 秒降至 120.57/246.03 秒，但布局同时变化，无法隔离 GPU 数量贡献。

**「启示」** 这项首日支持展示超大 MoE 扩散模型可跨 GPU 与 NPU 运行，但显存、稀疏与卸载收益必须连同输出漂移、预取调度和混杂基准条件一起评估。

**标签**: `#MoE diffusion models`, `#expert parallelism`, `#quantization`, `#GPU memory optimization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：高效可靠的跨硬件 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步强化学习训练要求 rollout 引擎持续同步策略权重，但当长响应跨越多次权重更新时，全量同步、单点调度瓶颈以及训练与推理之间的数值不一致，都会限制扩展和排障。

**「方案」** vime v0.4.0 将完全异步 rollout 扩展到多节点，由各节点并行调度请求、全局调度器组装批次，并用 PipelineRL 在权重同步时暂停解码、保留请求状态和 KV cache，而不是中止请求；作者报告在 2×16 NPU 上，每步 rollout 时间从 451.65 s 降至 383.24 s（-15.15%），端到端吞吐提高 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架，将 HTTP 协调与张量传输解耦；稀疏增量同步在首次同步保存分片快照，之后逐位比较并只发送变化值和索引，使 Qwen3-30B-A3B 的单次载荷从 56.87 GiB 降至 0.38 GiB（-99.33%），同步时间下降 60.2%，生成结果与全量同步一致，但目前尚未打包传输。在线投机解码利用 Actor 中间特征训练 DSpark/EAGLE3 草稿模型并热更新到 vLLM；在 30 轮 GRPO 中，DSpark 将 rollout 从 93.1 s 缩短至 46.0 s（2.02×），整步从 178.3 s 降至 147.0 s（1.21×）。此外，Weight Checker、Trace Replay 和分数中心化用于定位训练-rollout 分歧，并支持请求续跑、故障引擎重启和检查点回滚；Accelerator 接口新增原生 Ascend NPU 支持并改进 ROCm。

**「启示」** 这些改进表明，在长序列异步 RL 训练中，保留状态的执行重叠、利用权重稀疏性以及可验证的一致性机制，是提升端到端效率与可靠性的关键，也让同一套训练流程更容易扩展到不同硬件。

**标签**: `#RL training infrastructure`, `#weight synchronization`, `#speculative decoding`, `#distributed training`, `#vLLM`

---
{% endraw %}
