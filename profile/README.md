<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/org-banner-dark.png">
  <img src="assets/org-banner-light.png" alt="Project-Shinkirou — Open-source native runtimes and tools for visual novels">
</picture>

# Project-Shinkirou

**Open-source native runtimes and tools for visual novels.**
<br>
**让每一部视觉小说，在今天的设备上自由延续。**

[Official Portal / 官方门户](https://project-shinkirou.github.io/) · [Download ShinkiEMU / 下载](https://project-shinkirou.github.io/en/shinkiemu/#download) · [Compatibility / 兼容性](https://project-shinkirou.github.io/en/shinkiemu/compatibility/) · [Documentation / 文档](https://project-shinkirou.github.io/en/shinkiemu/docs/) · [Discussions / 社区讨论](https://github.com/Project-Shinkirou/ShinkiEMU/discussions)

</div>

---

## Our Projects / 核心项目

| Project | Role | Status | Links |
|---|---|---|---|
| **[ShinkiEMU](https://github.com/Project-Shinkirou/ShinkiEMU)** | Cross-platform visual novel library manager and modular host for 16 native cores across 13 engine families (Windows, Linux, macOS, Android, iOS, OpenHarmony) | **Active Beta** | [Portal](https://project-shinkirou.github.io/en/shinkiemu/) · [Releases](https://github.com/Project-Shinkirou/ShinkiEMU/releases) · [Docs](https://project-shinkirou.github.io/en/shinkiemu/docs/) |
| **[ShinkiEMU-CoreKit](https://github.com/Project-Shinkirou/ShinkiEMU-CoreKit)** | Stable C ABI v3, Rust Core SDK, build tooling, and standalone core CI contract shared by all ShinkiEMU cores | **Active** | [Repository](https://github.com/Project-Shinkirou/ShinkiEMU-CoreKit) · [ABI Guide](https://github.com/Project-Shinkirou/ShinkiEMU/blob/main/docs/en/core-abi.md) |
| **[Project-Shinkirou.github.io](https://github.com/Project-Shinkirou/Project-Shinkirou.github.io)** | Official trilingual web portal (简体中文 / English / 日本語), live compatibility index, core catalog, Luau patch library, and documentation site | **Active** | [Website](https://project-shinkirou.github.io/) · [Status](https://project-shinkirou.github.io/en/status/) |
| **[RoukakuEngine](https://github.com/Project-Shinkirou/RoukakuEngine)** | Open-source native 2D visual novel engine, player, editor, and shared Rust runtime libraries powering ShinkiEMU | **Source Public** (feature dev paused) | [Portal](https://project-shinkirou.github.io/en/roukaku/) · [Docs](https://project-shinkirou.github.io/en/roukaku/docs/) |

## About Our Core Repositories / 关于组织内的核心仓库

First-party cores (`shinki-emu-*`) and external adapter forks build and package independently against `ShinkiEMU-CoreKit`. Adapter forks keep the ShinkiEMU C ABI v3 adapter on `shinki` and upstream-ready fixes on `master`. See the [organization charter / 组织宪章](https://github.com/Project-Shinkirou/.github/blob/main/CHARTER.md) for branch, contribution, and release rules.

## Join the Community / 参与社区

- **Ask & share:** [ShinkiEMU GitHub Discussions](https://github.com/Project-Shinkirou/ShinkiEMU/discussions)
- **Contribute without coding:** Submit a [Game Compatibility Report](https://github.com/Project-Shinkirou/ShinkiEMU/issues/new?template=compatibility.yml), improve trilingual docs/translations, or share reviewed [Luau Patches](https://github.com/Project-Shinkirou/ShinkiEMU/issues/new?template=patch.yml).
- **Contribute code:** Start with [ShinkiEMU Contributing Guide](https://github.com/Project-Shinkirou/ShinkiEMU/blob/main/CONTRIBUTING.md).

> [!IMPORTANT]
> **100% Free & Open Source · No Donations Accepted**
> All Project-Shinkirou software is completely free and open source — download only from our [official portal](https://project-shinkirou.github.io/) or GitHub Releases. We do not accept financial donations; starring our repos, sharing real compatibility reports, and contributing PRs are the best ways to support us.