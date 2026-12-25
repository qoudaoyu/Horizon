---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 18 items, 5 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 adds FP8-KV attention, new models, and Rust API features](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 Released as Rust and WebAssembly Rewrite](#item-tech-news-2) ⭐️ 7.0/10
3. [The Grug Brained Developer Essay Draws Hacker News Discussion](#item-tech-news-3) ⭐️ 7.0/10
4. [Tencent Hunyuan releases open-weight Hy4.1 flash with 1M-token context](#item-tech-news-4) ⭐️ 7.0/10
5. [Researchers Document Widespread PyTorch KL Divergence Errors, Offer Open-Source Fix](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 adds FP8-KV attention, new models, and Rust API features](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is out with 1,055 commits from 427 contributors, spanning new models, attention and KV-cache changes, speculative decoding, and a Rust frontend that now supports Anthropic \`/v1/messages\` and \`/v1/messages/render\`. The release adds Qwen4 MoE support across NVIDIA, AMD ROCm, and Intel XPU, Amazon-FMR Ergo on NVIDIA and AMD MI350X/MI355X, and multimodal models including Molmo3 and SigLIP2 NaFlex. On Hopper SM90 it adds native FP8-KV attention via FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, and a CAKE attention backend. Prebuilt artifacts include CUDA 13.2 PyPI wheels and Docker images, including a default CUDA 13.2 image on Python 3.14, plus ROCm 10.1, XPU, and CPU images; \`pip install vllm\` installs the CUDA 13.2 build.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an LLM inference and serving engine distributed as Python wheels and Docker images for CUDA, ROCm, XPU, and CPU targets. This release updates its existing model-support, attention-backend, KV-cache, speculative-decoding, and Rust-frontend layers, including replacing legacy components such as \`gptq\_gemm\`/\`ExllamaLinearKernel\` and the \`oss-harmony\` parser.

**「Impact」** Rust-frontend users who relied on the \`oss-harmony\` parser must account for its removal in v0.36.0, which replaces it with a native gpt-oss Harmony renderer and unified parser.

**Tags**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#speculative decoding`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 Released as Rust and WebAssembly Rewrite](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as a Rust-rewritten, WebAssembly-based decentralized platform, according to the supplied item. Commenters note that this is not the Java-era Freenet: that project was renamed Hyphanet, while the current Freenet was previously called Locutus. The supplied material contains no release notes, platform requirements, or measured performance details.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The official announcement describes Freenet 1.0 as a decentralized replacement for the World Wide Web, released by Ian Clarke on December 25, 2026. Commenters connect it to the early-2000s Freenet lineage, saying the older project was renamed Hyphanet after Locutus took the Freenet name.

**「Community discussion」** Commenters debate whether strong anonymity is Freenet's essential differentiator, with one arguing that without it the platform offers little over the conventional internet, while another asks what protects a contributor's compute from being used by malicious actors. A WebAssembly toolchain developer also argues that platform-specific Wasm ABIs, including the kind Freenet uses, make automatic toolchain support difficult.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralization`, `#P2P networks`, `#WebAssembly`, `#open source`

---

<a id="item-tech-news-3"></a>
### [The Grug Brained Developer Essay Draws Hacker News Discussion](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer, a 2022 essay arguing for simplicity and vigilance against software complexity, was posted to Hacker News on December 25, 2026, prompting discussion among developers about abstraction and maintainability. The item is a revisit of the essay rather than a new release or version, and the thread focuses on how its advice applies to future maintenance.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The essay's premise is that software complexity is a persistent source of maintenance difficulty, so developers should scrutinize abstractions and extra machinery that make code harder to understand. Its deliberately blunt “grug” voice is part of its appeal, according to commenters.

**「Community Discussion」** Commenters largely endorsed the essay's warnings: one said they ask juniors to imagine maintaining the code in five years, and another called it the first thing a junior programmer should read. A dissenting commenter argued that many spaghetti codebases suffer from too little abstraction and architecture, not too much, while another linked an August 2025 “AI appendix” offering a snapshot of LLM coding at the time.

**Tags**: `#software engineering`, `#complexity`, `#maintainability`, `#programming culture`, `#developer advice`

---

<a id="item-tech-news-4"></a>
### [Tencent Hunyuan releases open-weight Hy4.1 flash with 1M-token context](https://aihot.news/daily/2026-12-25) ⭐️ 7.0/10

Tencent Hunyuan released Hy4.1 flash and an INT4-quantized version as open weights on Hugging Face, ModelScope, and AtomGit. The model has 220B total parameters, including 63.5B Engram parameters, with about 12B activated per token; it accepts text and image input, produces text output, and supports a 1M-token context window. The digest provides specifications but no benchmark results.

rss · AIHOT 日报 · Dec 25, 00:00

**「Why the parameter split matters」** In mixture-of-experts language models, only a fraction of the parameters is activated for each token, so total parameter count and per-token compute can differ substantially. Hy4.1 flash follows that pattern with 220B total parameters and roughly 12B active per token; the digest does not explain the role of the 63.5B Engram parameters.

**「For developers」** Developers can obtain both the full and INT4-quantized weights from three model hubs, enabling self-hosted evaluation for long-context and image-input workloads. The digest does not list hardware requirements or benchmark scores, so deployment cost and model quality remain unverified.

**Tags**: `#Tencent Hunyuan`, `#open-weight models`, `#mixture-of-experts`, `#long-context LLMs`, `#AI security`

---

<a id="item-tech-news-5"></a>
### [Researchers Document Widespread PyTorch KL Divergence Errors, Offer Open-Source Fix](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2) ⭐️ 7.0/10

Researchers from six universities report that PyTorch's KL divergence can return negative values and, for closely matched distributions, can be wrong in both its value and gradient—including the gradient's sign—on CPU and GPU. Testing 8.5 million input combinations against high-precision reference results, the team says it has fixed all implementations evaluated; in one cited case, the same code produced a negative CPU result and a GPU result roughly 11 times the true value. The fixed code has been open-sourced and an issue filed with PyTorch, but no merge or upstream release is reported.

rss · 量子位 · Dec 25, 03:06

**「Background」** KL divergence is defined to be nonnegative, but conventional closed-form computations can lose accuracy when the two distributions are nearly identical—a regime the associated paper says was tested across 18 closed-form KL families and F.kl\_div. In practice, negative PyTorch outputs have often been dismissed as floating-point noise and clamped to zero, which would conceal rather than resolve value and gradient errors.

**「Impact」** Users applying KL divergence to close distributions—as in knowledge distillation, RLHF, and model quantization—cannot treat clamping negative outputs to zero as a complete workaround, because the reported errors also affect gradient magnitude and sign. Until the submitted fix is merged and released by PyTorch, those users would need to track the issue or adopt the open-source implementation to obtain the corrected behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://grafy.ai/news/research-reveals-widespread-errors-in-pytorch-kl-divergence-calculations">Errors in PyTorch KL divergence — Grafy News</a></li>
<li><a href="https://arxiv.org/abs/2611.30835">The KL Divergence Is Never Negative, Except in PyTorch</a></li>

</ul>
</details>

**Tags**: `#PyTorch`, `#numeric correctness`, `#KL divergence`, `#open source`, `#software testing`

---
{% endraw %}
