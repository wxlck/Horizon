---
layout: default
title: "Horizon Summary: 2027-01-02 (EN)"
date: 2027-01-02
lang: "en"
---

{% raw %}
> From 39 items, 1 important content pieces were selected

---

**Technology News**
1. [Rust-based UEFI driver unlocks NVIDIA GPU security features](#item-tech-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Rust-based UEFI driver unlocks NVIDIA GPU security features](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

The nv-uefi-unlocker project releases a Rust-based UEFI pre-driver that bypasses NVIDIA GPU security features such as Secure Scrubbing and PLM restrictions on RTX 20, 30, and 40 series cards. This tool targets Windows, Linux, and Hackintosh systems, offering a signed booter and arbitrary PLM attack capabilities.

github · physicsdolphin · Jan 2, 02:58

**「Background」** NVIDIA GPUs implement security features like Secure Scrubbing and PLM \(Persistent Memory\) restrictions to protect data integrity. UEFI pre-drivers execute before the operating system to manipulate hardware resources, making them a necessary prerequisite for this type of bypass.

**「Impact」** Users can bypass NVIDIA's Secure Scrubbing and PLM restrictions to access hardware resources or modify GPU behavior on supported RTX and GTX 16 series cards.

**Tags**: `#nvidia`, `#uefi`, `#gpu`, `#rust`, `#hardware-security`

---
{% endraw %}
