---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 42 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-tech-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [unkernel：编译为 WebAssembly 的真实 Linux 内核](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel 是一个将真实 Linux 内核编译为 WebAssembly 的项目，由 Pooya Parsa 开发。它通过 unkernel-rs 包和 Wasmtime 引擎提供 Linux 7.x 微虚拟机，相比 v86 等模拟器体积更小且速度更快。该技术已在浏览器和 Cloudflare Durable Objects 等服务器端沙箱中验证可用。

rss · Simon Willison · 12月31日 23:47

**「背景」** 之前的 WebAssembly 环境通常依赖 v86 等模拟器来运行完整的计算机系统，而 unkernel 则直接在 WASM 中运行编译后的原生内核。

**「影响」** 这使得在 Cloudflare Durable Objects 中运行完整的 Linux 机器成为可能，为开发者提供了更轻量级的服务器端沙箱方案。

**标签**: `#WebAssembly`, `#Linux`, `#Open Source`, `#Systems Programming`, `#Sandbox`

---
{% endraw %}
