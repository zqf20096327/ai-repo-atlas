# bd-loser/opencode-bionic

⭐ 64 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**在 Android/Termux 上原生运行 opencode AI 编程 agent 的打包仓库**

将开源终端 AI 编程 agent opencode 移植到 Android Bionic (aarch64) 的分发项目：因上游仅提供 glibc 二进制，此仓库通过修补 Bun 运行时、重编 opentui 为 android-arm64 .so，组装成单个自包含 .deb，经签名 apt 仓库安装，无需 root/proot/chroot。提供 stable/v1/dev 三条渠道，每小时自动跟进上游发布；stable 与 v1 内嵌 Rune Web UI，可离线通过浏览器（PWA）访问。最低要求 Android 10，仅支持 arm64-v8a。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bionic 原生单文件 .deb，无需 root/proot/chroot/glibc
- stable/v1/dev 三渠道，每小时自动跟进上游发布
- 内嵌 Rune Web UI（PWA），可离线使用
- Bun 运行时与 opentui 针对 Bionic/16KiB 页重编

## 适用场景

- 在 Android 手机 Termux 上运行终端 AI 编程 agent
- 无桌面环境下通过浏览器 Web UI 使用 opencode
- 需要 1.x 旧版或 dev 分支的 Android 用户

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > opencode, the open-source AI coding agent, running
> L137: An open-source, terminal-based AI coding agent — MIT-licensed and
> L141: binaries for macOS, Linux, and Windows — **but none for Android**. This repo

## 星数曲线

```mermaid
xychart-beta
    title "bd-loser/opencode-bionic 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 45 --> 64
    line [46, 49, 50, 51, 52, 53, 55, 57, 59, 60, 61, 62, 63, 62, 63]
```

2026-11-25 46 → 2026-12-24 63（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6f9fbef43b2e` · [字段定义](../../DATASET.md)*
