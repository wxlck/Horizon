---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: "en"
---

{% raw %}
> From 42 items, 1 important content pieces were selected

---

**Technology News**
1. [unkernel: Real Linux Kernel Compiled to WebAssembly](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [unkernel: Real Linux Kernel Compiled to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel is a new project that compiles a real Linux kernel to WebAssembly, offering a smaller and faster alternative to emulators like v86. It runs Linux 7.x micro-VMs via the unkernel-rs package using Wasmtime, enabling direct syscall handling in browsers and server-side sandboxes. The project is already being used by computerplease to run full Linux machines inside Cloudflare's Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Simon Willison previously experimented with v86, an emulator that runs a full computer in the browser, which unkernel improves upon by compiling the actual kernel to WebAssembly.

**「Impact」** Developers can now run Linux 7.x micro-VMs directly in WebAssembly environments, enabling more secure and lightweight server-side sandboxes compared to full emulation.

**Tags**: `#WebAssembly`, `#Linux`, `#Open Source`, `#Systems Programming`, `#Sandbox`

---
{% endraw %}
