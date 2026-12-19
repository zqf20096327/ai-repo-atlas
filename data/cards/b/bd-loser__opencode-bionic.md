# bd-loser/opencode-bionic

⭐ 62 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**为 Android/Termux 提供原生 Bionic aarch64 的 opencode 安装包**

该项目将上游开源终端 AI 编码代理 opencode 移植到 Android：上游仅发布 glibc 二进制，Android Bionic 链接器无法加载，此仓库通过为 Bionic 修补 Bun 运行时、重建 android-arm64 版 opentui，组装出单个自包含 .deb，经签名 APT 仓库以 stable/v1/dev 三条渠道自动发布（随上游约每小时更新）。提供原生 TUI 与内嵌 Web UI（opencode serve），无需 root/proot/chroot。要求 aarch64 设备、Android 10 以上。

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

- Bionic 原生编译：修补版 Bun 运行时 + android-arm64 opentui，单自包含 .deb
- 签名 APT 仓库三渠道（stable/v1/dev），上游发布后约 1 小时内自动构建
- 内嵌 Rune Web UI，opencode serve 后浏览器/PWA 可用
- 支持通过 install.sh 按版本或上游 commit 精确安装

## 适用场景

- 在 Android 手机 Termux 中直接运行 AI 编码代理
- 无需 root 或 proot 的原生终端开发环境
- 在手机浏览器通过 Web UI 使用 opencode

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 39 --> 64
    line [41, 42, 46, 49, 50, 51, 52, 53, 55, 57, 59, 60, 61, 62, 62]
```

2026-11-20 41 → 2026-12-19 62（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1913b8cce915` · [字段定义](../../DATASET.md)*
