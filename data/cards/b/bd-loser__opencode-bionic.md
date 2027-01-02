# bd-loser/opencode-bionic

⭐ 65 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**opencode 编码代理的 Android/Termux 原生 aarch64 构建与 apt 仓库**

将上游开源终端 AI 编码代理 opencode 移植到 Android Bionic（aarch64）的发行项目：因上游只发布 glibc 二进制而 Android 无法加载，该项目提供为 Bionic 修补的 Bun 运行时、android-arm64 重建的 opentui 库，并编译为单个自包含 .deb，通过签名 apt 仓库分发 stable/v1/dev 三个渠道，由上游发布自动触发的流水线构建（约每小时同步）。内嵌 Rune Web UI，支持浏览器 PWA 使用。用户为希望在 Android 手机 Termux 中本地运行 opencode 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 root/proot/chroot/glibc 的单个自包含二进制
- 三渠道（stable/v1/dev）签名 apt 仓库，自动跟踪上游约一小时
- 内嵌 Rune Web UI（PWA，可离线，opencode serve/pair）
- 支持所有上游模型提供方：Anthropic、OpenAI 及任何 OpenAI 兼容端点

## 适用场景

- 在 Android 手机 Termux 中直接运行 opencode 编码代理
- 通过手机浏览器以 PWA 方式使用 Web UI
- 安装或固定特定历史版本的 opencode 构建

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > opencode, the open-source AI coding agent, running
> L137: An open-source, terminal-based AI coding agent — MIT-licensed and
> L146: opencode's TUI runs on opentui, a native Zig library.

## 星数曲线

```mermaid
xychart-beta
    title "bd-loser/opencode-bionic 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 50 --> 66
    line [51, 52, 53, 55, 57, 59, 60, 61, 62, 63, 62, 63, 64, 65, 65]
```

2026-12-03 51 → 2027-01-02 65（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `04b4b18e14a7` · [字段定义](../../DATASET.md)*
