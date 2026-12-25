---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 18 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 新增多模型硬件支持并优化 KV 缓存](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust 重写与 WebAssembly 平台](#item-tech-news-2) ⭐️ 7.0/10
3. [《Grug Brained Developer》谈软件复杂性](#item-tech-news-3) ⭐️ 7.0/10
4. [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](#item-tech-news-4) ⭐️ 7.0/10
5. [PyTorch KL 散度被曝负值与梯度错误，团队开源修复](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 新增多模型硬件支持并优化 KV 缓存](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含来自 427 名贡献者（其中 107 名为新贡献者）的 1,055 个提交，为 NVIDIA、AMD ROCm 和 Intel XPU 部署新增 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 等模型支持。该版本在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8-KV 注意力，并新增全注意力使用 NVFP4 KV 缓存、滑动窗口层使用 FP8 的混合配置以及 \`--attention-backend CAKE\` 选项。推测解码方面加入 ZAYA1.5-8B-Diffusion 自推测解码、独立的 Cohere DSpark 草稿模型和层级 LM head，Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/messages/render\` 接口。用户可通过 \`pip install vllm\` 安装默认 CUDA 13.2 轮子，或使用 \`vllm/vllm-openai:v0.36.0\` 等标签的 Docker 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型推理的引擎；其注意力后端、KV 缓存和推测解码分别影响显存占用、缓存布局与逐 token 生成效率。v0.36.0 的改动集中在这三类组件，并扩展了对新模型和更多加速器的兼容范围。

**「影响」** 依赖 Anthropic 风格接口或 gpt-oss Harmony 渲染的用户需注意：Rust 前端新增 \`/v1/messages\` 与 \`/v1/messages/render\`，同时以原生 gpt-oss Harmony 渲染器和统一解析器取代 \`oss-harmony\`，升级前应检查现有请求格式和渲染器配置。

**标签**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#speculative decoding`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：Rust 重写与 WebAssembly 平台](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，分析摘要将其描述为 Rust 重写、基于 WebAssembly 的去中心化平台，面向点对点网络场景。现有材料没有给出性能数据、匿名性保证或节点运行条件，因此目前能确认的是版本发布与实现路线，而不是可验证的匿名或去中心化效果。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 据社区评论，当前名为 Freenet 的项目此前叫 Locutus，而 2023 年前使用 Freenet 名称的旧项目后来改名为 Hyphanet；旧版以 Java 实现，新版则是 Rust 重写，两者目标相近但并非同一代实现。

**「影响」** 对用户和文档维护者而言，Freenet 名称已从旧项目转移到 Locutus 项目，检索资料时需区分当前 Freenet 1.0 与旧项目 Hyphanet，否则可能把旧项目的匿名文档存储能力误认为新平台的特性。

**「社区讨论」** 评论区的争论集中在匿名性：有人认为若 Freenet 不能提供强匿名性，就相对现有互联网缺乏独特价值；也有评论认为匿名性同时支撑非法内容与真正言论自由。另有开发者抱怨多数 Wasm 平台各自定义 ABI，增加工具链适配难度，并有用户追问节点如何避免为恶意行为者提供算力。

**标签**: `#Freenet`, `#decentralization`, `#P2P networks`, `#WebAssembly`, `#open source`

---

<a id="item-tech-news-3"></a>
### [《Grug Brained Developer》谈软件复杂性](https://grugbrain.dev/) ⭐️ 7.0/10

2022 年文章《The Grug Brained Developer》于 2026 年 12 月 25 日再次出现在 Hacker News，面向关心代码可维护性的开发者。此次没有新版本或新功能发布，讨论对象仍是这篇常青文章。文章的核心主张是复杂性“非常、非常糟糕”，并倡导以简单、克制的方式组织代码，警惕过度复杂化。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 文章以“grug”开发者的口吻讨论编程实践，把复杂性视为需要持续防范的问题。这一提醒涉及软件工程中抽象、架构与长期可维护性之间的取舍。

**「社区讨论」** 评论区中，一位读者认为这篇文章是初级开发者入职时首先该读的文章，另一位则指出许多意大利面式代码恰恰源于抽象和架构不足，而非抽象过多。还有读者分享了自己在 2025 年 8 月补写的 LLM 编码附录。

**标签**: `#software engineering`, `#complexity`, `#maintainability`, `#programming culture`, `#developer advice`

---

<a id="item-tech-news-4"></a>
### [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](https://aihot.news/daily/2026-12-25) ⭐️ 7.0/10

AIHOT 12 月 25 日日报报道，腾讯混元以开源权重发布 Hy4.1 flash 及其 INT4 量化版，已上线 Hugging Face、ModelScope 和 AtomGit；模型总参数 220B（含 63.5B Engram 参数），每 token 激活约 12B，支持文本与图像输入、文本输出，上下文窗口为 1M tokens。同一日报还汇总了可灵 Kling 4.5 Preview、OpenAI 对 ChatGPT 和 Codex 声音生成的改进、蚂蚁 inclusionAI 开源终端编码 Agent Ling-Harness、Claude Code 的 /batch 演示，以及 JFrog 披露的 Hugging Face 假冒 Qwen4 模型投毒事件。该日报只提供简短摘要和链接，未给出独立评测或性能对比数据。

rss · AIHOT 日报 · 12月25日 00:00

**「背景」** 混合专家（MoE）模型的总参数代表容量，但每个 token 只激活其中一部分参数，因此推理成本更接近激活参数量；1M 上下文则面向长文档、长代码等输入。对于日报中的投毒条目，JFrog 在 12 月 15 日披露，涉事 Hugging Face 仓库在真实 Qwen4 权重外，向 GGUF 聊天模板和 Ollama Modelfile 植入提示词注入，诱导编程智能体下载执行恶意程序；相关报道称检查时已有 2226 次下载。

**「影响」** 开发者若下载权重自部署，即使选择 INT4 量化版，也应按 220B 总参数和 1M 上下文核算内存/显存，不能只按 12B 激活参数估算；使用第三方 GGUF 权重或聊天模板时，应验证来源并限制智能体的自动下载与执行权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/">Agent Takeout: Hugging Face Model Delivers a RAT and Monero ...</a></li>
<li><a href="https://pepe.codes/docs/blog/huggingface-qwen4-poisoned-model">Hugging Face 假冒 Qwen4 投毒事件：聊天模板藏恶意提示词 · pepe.cod...</a></li>

</ul>
</details>

**标签**: `#Tencent Hunyuan`, `#open-weight models`, `#mixture-of-experts`, `#long-context LLMs`, `#AI security`

---

<a id="item-tech-news-5"></a>
### [PyTorch KL 散度被曝负值与梯度错误，团队开源修复](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2) ⭐️ 7.0/10

来自耶鲁、牛津、剑桥、复旦、维克森林大学以及香港城市大学（东莞校区）的研究团队发现，PyTorch 的 KL 散度实现不只是会输出数学上不应存在的负值：当两个分布非常接近时，其计算结果、梯度乃至梯度符号都会大面积出错，而这类场景正是知识蒸馏、RLHF 和模型量化最常用的。团队以可证明正确的高精度参考值为基准，在 850 万个输入上系统测量了 PyTorch 的两个 KL 接口，并给出了所有已发现问题的修复实现；报道配图显示同一行代码在 CPU 上算出负数、在 GPU 上比真实值大约 11 倍。修复代码已经开源，团队也已向 PyTorch 官方提交 issue，这意味着该修复在报道时点尚未进入官方发行版本。

rss · 量子位 · 12月25日 03:06

**「背景」** KL 散度在数学上永不为负，常被用来衡量两个概率分布的差异。据该报道，过去几年不断有用户在论坛报告 PyTorch 算出负的 KL 散度，得到的标准答复几乎都是“浮点误差，截断到 0 即可”。一篇 2026 年 11 月 23 日发布的 arXiv 论文（arXiv:2611.30835）在带认证参考值的 850 万个输入上覆盖了 18 个闭式 KL 族与 F.kl\_div，报告 CPU 与 GPU 上广泛存在数值与梯度错误；另有报道将这种负值称为实现中的“静默失败”，而非单纯的符号小错。

**「影响」** 对在知识蒸馏、RLHF 或量化中调用这些 KL 接口的用户来说，沿用“把负值截断到 0”的旧做法只能掩盖肉眼可见的负值，无法修正偏大的数值或错误的梯度方向。在修复被 PyTorch 官方合入之前，相关实践者需要自行采用团队开源的补丁实现，或对接近分布场景下的 KL 输出与梯度做独立校验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grafy.ai/news/research-reveals-widespread-errors-in-pytorch-kl-divergence-calculations">Errors in PyTorch KL divergence — Grafy News</a></li>
<li><a href="https://arxiv.org/abs/2611.30835">The KL Divergence Is Never Negative, Except in PyTorch</a></li>

</ul>
</details>

**标签**: `#PyTorch`, `#numeric correctness`, `#KL divergence`, `#open source`, `#software testing`

---
{% endraw %}
