---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 6 条重要资讯。

---

**Claude · OpenAI · Gemini 动态**
1. [OpenAI Python SDK v3.77.0：模型列表游标分页与 gpt-6.2-cyber 类型](#item-frontier-ai-1) ⭐️ 7.0/10
2. [Anthropic 据报在 Google 模型失窃后击退入侵尝试](#item-frontier-ai-2) ⭐️ 6.5/10

**科技新闻**
1. [NIST 公布 RSA 与 ECC 弃用及抗量子密码迁移时间表](#item-tech-news-1) ⭐️ 7.0/10
2. [终端模拟器指纹识别：转义序列泄露身份](#item-tech-news-2) ⭐️ 7.0/10
3. [Ladybird 独立浏览器引擎推出 Windows Alpha 版](#item-tech-news-3) ⭐️ 7.0/10
4. [USB-C 的隐藏复杂性：线缆能力、PD 与合规陷阱](#item-tech-news-4) ⭐️ 7.0/10

---

## Claude · OpenAI · Gemini 动态

<a id="item-frontier-ai-1"></a>
### [OpenAI Python SDK v3.77.0：模型列表游标分页与 gpt-6.2-cyber 类型](https://github.com/openai/openai-python/releases/tag/v3.77.0) ⭐️ 7.0/10

OpenAI 发布 openai-python v3.77.0（2026-12-29），为模型列表新增游标分页与自动迭代，可通过 \`after\`、\`limit\`、\`order\` 控制结果；\`AllModels\` 和 \`ResponsesModel\` 类型新增 \`gpt-6.2-cyber\`。该版本还加入 agent 会话、\`api\_key\_spend\_limit\_exceeded\` 与 \`audio\_input\_unavailable\` 会话错误处理、组织设置读写、API key 过期策略查询，以及 Cyber 访问模式等接口。兼容性方面，stable 和 beta Responses 中的 \`prompt\_cache\_breakpoint\` 变为“可省略但不可显式传 \`None\`”，类型检查器会拒绝 \`None\`；Models 页面的 \`next\_page\_info\(\)\` 仍返回 \`None\`，需用 \`next\_page\_info\(include\_cursor=True\)\` 或 \`has\_next\_page\(\)\` 检查后续结果。

github · openai-sdks\[bot\] · 12月30日 20:52

**「背景」** 此版本基于 v3.76.1。此前模型列表缺少游标分页与自动迭代控制，\`next\_page\_info\(\)\` 在 Models 页面对调用方不返回可用游标信息；同时 Responses 请求中 \`prompt\_cache\_breakpoint\` 虽为可选字段，但此前允许显式传入 \`None\`。

**「影响」** 升级后需检查两类代码：从 Responses 请求（stable 和 beta）中删除显式的 \`prompt\_cache\_breakpoint=None\`，改为直接省略该参数；模型分页逻辑不要依赖 \`next\_page\_info\(\)\` 的返回值，改用 \`has\_next\_page\(\)\` 判断或传 \`include\_cursor=True\` 获取下一页信息。需要处理 \`gpt-6.2-cyber\` 的代码可依赖已更新的 \`AllModels\`/\`ResponsesModel\` 类型。

**标签**: `#openai`, `#openai-python`, `#sdk`, `#api`, `#models`

---

<a id="item-frontier-ai-2"></a>
### [Anthropic 据报在 Google 模型失窃后击退入侵尝试](https://news.google.com/rss/articles/CBMisAFBVV95cUxNR3I3NzFZaWRhbXpGWklhV21val8zYTRfSi04WnUzVkdrMmJBQWNrTndtVl9UZW1pT2ZjVHZxUTZpOEFpWkxOUTJzd3pVQ2wyVnJxRTg0THdIdTFCdEhzbEp3b1c3NmJ5cndBZmVQTmdZOXh4dEtVTC1NR2t3TzlCUGQtNVVKc1JEVmhqZ3pndUVpLWNmZm5QalVuY0VucHF0Yk9Ea0RPSkdaTXdhTnA1WA?oc=5) ⭐️ 6.5/10

SiliconANGLE 报道（标题使用“reportedly”表述）称，Anthropic 在 Google 模型技术遭窃后击退了针对自身的入侵尝试。报道未披露攻击者身份、入侵手法、发生时间、受影响系统，也未说明 Anthropic 是否已确认该事件或与 Google 模型失窃存在直接关联。该消息目前仅为媒体标题级报道，尚无 Anthropic 或 Google 的官方确认。

google\_news · SiliconANGLE · 12月30日 22:24

**「背景」** 在此次报道前数日，Google 发布了名为 Gemini Titanium 的前沿网络安全模型，Anthropic 与 OpenAI 也发布了强调网络安全能力的新模型。

**「影响」** 对使用 Gemini 的开发者而言，Google 已确认攻击者曾入侵其云测试环境并窃取两个 Gemini 模型的代码；应优先检查测试环境的网络隔离、访问凭据和模型资产访问日志，而不是把该事件仅视为 Anthropic 的孤立安全问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html">Anthropic and OpenAI Launch New AI Models With Stronger...</a></li>
<li><a href="https://www.nytimes.com/2026/12/29/technology/google-attacker-stole-code-ai-models.html">Google Says Attacker Stole Code From Two Gemini A.I. Models</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>

</ul>
</details>

**标签**: `#anthropic`, `#google`, `#gemini`, `#security`, `#incident`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 公布 RSA 与 ECC 弃用及抗量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的加密算法迁移项目页面列出了从易受量子攻击的公钥算法转向抗量子密码的时间表；社区评论引用页面称，2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用。该页面提供的是迁移与弃用日程，而非新的密码算法标准，因此并不等于相关部署已经完成。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 于 2026 年 10 月 27 日发布 IR 8547 最终版，说明从量子脆弱算法过渡到抗量子数字签名和密钥建立方案的路径，并为联邦机构列出时间线和迁移活动。NIST 的时间表页面随后把这些目标对应到具体截止日期：2027 年 12 月 31 日之后，部分椭圆曲线被禁止，仅保留对已受保护信息进行签名验证和密钥重算的旧用法；2028 年 12 月 31 日之后，RSA 和 P-384 及以上曲线的椭圆曲线密码被弃用。

**「影响」** 这意味着仍在签发或依赖 RSA 和大曲线 ECC 的长期系统，需要尽早把算法盘点、供应商支持以及密钥和证书生命周期纳入迁移计划，而不能只等技术切换。

**「社区讨论」** 评论者主要争论时间表是否足够激进：一人认为 2028 年后才弃用 RSA 和 P-384 以上 ECC 是非常长的时间，另一人则认为完全转向抗量子密码的期限已相当激进，还有人认为该页面相较上月没有多少新信息。也有非密码专业用户询问当下应如何选择 SSH 密钥和 JWT 算法，另有评论猜测存在针对 256 位 EC 的经典攻击，但这只是未经证实的推测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#security engineering`, `#cryptographic migration`, `#public key infrastructure`

---

<a id="item-tech-news-2"></a>
### [终端模拟器指纹识别：转义序列泄露身份](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这场演讲考察终端模拟器在接收精心构造的转义序列时会泄露多少信息，以及终端即使在自报身份时为何仍可被指纹识别。讲者通过转义序列探测终端行为，说明不同模拟器会暴露可区分的特征。其重点在于隐私与安全影响：依赖终端自报类型或自动应答并不能保证匿名。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端转义序列的安全问题由来已久：20 世纪 90 年代的 PK Safe ANSI 曾阻止键盘重映射攻击，HD Moore 在 2003 年的《Terminal Emulator Security Issues》论文中重点讨论了通过窗口标题应答实施命令注入。据 40C3 的演讲说明，这次报告把关注点从代码执行转向信息泄露。

**「影响」** 对需要隐藏终端身份的用户而言，直接后果是仅设置 TERM 或依赖终端自动应答不足以避免被识别；不可信主机可通过转义序列探测模拟器实现并据此区分会话。

**「社区讨论」** 有与会者报告，Unicode 字符宽度测量和光标位置报告（CPR）的响应延迟都可用于识别不自报身份的终端，并提到已为此开发工具；另一位用户给出正面用例，称识别字体能让 ASCII 艺术编辑器更准确地导出 PNG/GIF。也有评论者质疑基于转义序列的自动探测，认为不可靠的启发式既可能失败又侵犯隐私，宁可让用户直接选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#escape sequences`, `#security`

---

<a id="item-tech-news-3"></a>
### [Ladybird 独立浏览器引擎推出 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 的独立、非 Chromium 浏览器引擎现已推出 Windows 平台的 Alpha 版本，面向希望在该系统上试用这一引擎的用户。当前发布属于 Alpha 预览，而非生产就绪版本。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 此前已在 macOS 和 Linux 提供 Alpha，项目也曾表示 Windows 支持将在后续阶段推进；距 macOS/Linux Alpha 约五周后，原生 Windows 构建现已推出。据项目页面及报道，该 Windows 构建为 x64 版本（2026.53.0），沿用同一引擎，使用 Direct3D 绘制页面、由 GPU 解码视频，并在沙箱中运行网页内容，同时接入 Windows 拼写检查、媒体控制和自动更新。

**「影响」** 由于仍是 Alpha 软件，项目方提醒部分网站会无法正常工作、浏览器也可能崩溃；用户可在浏览器内报告损坏站点，并在崩溃后查看报告再决定是否发送。

**「社区讨论」** 评论者 Rezo 称赞 Ladybird 是首个适合嵌入、性能好、运行时小且许可证合适的非 Chromium 引擎，并称已把它用作一个终端图形框架的网页渲染后端；评论者 gregsadetsky 则报告，在 macOS 上密集 Canvas 站点略慢于 Chrome，某个 WebAssembly 乐器的延迟多约 50–100 毫秒。评论者 spapas82 自述首次启动占用 112MB，打开 google.com 为 204MB，播放 YouTube 视频为 570MB，打开 5–6 个重型站点约 1.5GB，且关闭后内存迅速回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird Ladybird Browser Alpha Lands on Windows | PithWire Ladybird brings its from-scratch browser engine to Windows in ... Ladybird releases its independent browser for Windows as an ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ...</a></li>
<li><a href="https://pithwire.com/en/articles/ladybird-is-now-available-for-windows/">Ladybird Browser Alpha Lands on Windows | PithWire</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ladybird: Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#Ladybird`, `#Windows`, `#web platform`

---

<a id="item-tech-news-4"></a>
### [USB-C 的隐藏复杂性：线缆能力、PD 与合规陷阱](https://chuck.is/usb-c/) ⭐️ 7.0/10

Hacker News 上的一篇技术长文《Down the USB-C rabbit hole》深入梳理了 USB-C 在线缆能力、e-marker 与 Power Delivery 协商方面的隐藏复杂性，重点落在合规与故障诊断上；这是一篇工程参考型解读，而非厂商发布或标准变更。文章引发的讨论集中在两个实际问题上：廉价 USB-C 设备常常不按 PD 规范实现，因而无法用合规充电器充电；一旦不充电，用户也无法从现象判断故障出在线缆、端口还是设备。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 只标准化了接口形状与 24 针的引脚定义，并不要求每条线缆或每台设备都接满全部针脚，供电则依赖 CC 线上的上拉/下拉电阻来协商。承载 5 A 电流或高速数据通道的线缆内置 e-marker 芯片，在 USB Power Delivery 发现阶段向源端或受电端报告其电流、电压与速率能力；没有 e-marker 的无源 C-to-C 线缆会被合规的 PD 源限制在 3 A（60 W）。

**「影响」** 对想把所有设备统一到 USB-C 的用户，具体后果是部分带 USB-C 口的廉价设备无法从 PD 合规充电器取电，而且失败时通常没有任何提示说明问题出在充电器、线缆、端口还是设备。评论中给出的应对方式有两种：用 whatcable（macOS）或 usbeehive（Linux 上的 Rust 实现，另配 GNOME 扩展 usbee）读取线缆的 e-marker 数据以诊断能力，或者随身带一根 USB-A 转 USB-C 短线，从 USB-A 口给这类设备充电。

**「社区讨论」** 评论者看法分化：at1as 认为 USB-C 只是把过去显而易见的物理不兼容换成了更难排查的静默失败，blfr 则认为可以真正统一到 USB-C 是一种解脱；jwr 指出许多廉价 USB-C 设备只在同样不合规的充电器上测试过，zackmorris 则询问是否存在可查部件号合规性的登记库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hackaday.com/2023/01/04/all-about-usb-c-resistors-and-emarkers/">All About USB-C: Resistors And Emarkers - Hackaday Why Does the Same USB-C Cable Refuse to Charge Another Device? What Is an E-Marker? How E-Marker Chips Work in USB-C Cables ... This free app tells me exactly what my USB cables can do ... USB-C E-Marker Cables: Verify Power, Data and Identity USB-C E-Marker Chips and Keyboard Safety - mechkeyfoundry.com</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-31-usb-c-rabbit-hole/">Why Does the Same USB-C Cable Refuse to Charge Another Device?</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#hardware`, `#power delivery`, `#standards compliance`, `#diagnostic tools`

---
{% endraw %}
