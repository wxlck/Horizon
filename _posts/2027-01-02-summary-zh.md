---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: "zh"
---

{% raw %}
> 从 39 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [Rust UEFI 驱动解锁 NVIDIA GPU 安全功能](#item-tech-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust UEFI 驱动解锁 NVIDIA GPU 安全功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动程序，旨在解锁 RTX 20、30、40 和 GTX 16 系列显卡的安全特性（如 Secure Scrubbing 和 PLM 限制），支持 Windows、Linux、Hackintosh 及所有 EFI 启动系统。

github · physicsdolphin · 1月2日 02:58

**「背景」** UEFI 预驱动程序是一种在操作系统启动前加载的低级固件组件，用于直接访问和操纵硬件资源。该工具专门针对 NVIDIA 显卡的安全机制（如 Secure Scrubbing 和 PLM）进行操作。

**「影响」** 用户可以在支持的 NVIDIA 显卡上绕过硬件安全限制，从而允许对 GPU 资源进行更底层的访问和修改。

**标签**: `#nvidia`, `#uefi`, `#gpu`, `#rust`, `#hardware-security`

---
{% endraw %}
