# bd-loser/opencode-bionic

⭐ 62 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**为 Android/Termux 提供原生 Bionic aarch64 版 opencode 编码代理**

将开源终端 AI 编码代理 opencode 移植到 Android（Termux）的发行项目：上游只提供 glibc 二进制，Android 的 Bionic 链接器无法加载，该项目通过为 Bionic 修补 Bun 运行时、以 @androidtui/* 包重建 opentui，产出单个自包含 .deb，经签名 APT 仓库发布 stable/v1/dev 三条渠道，每小时自动跟随上游发版。自带 Rune Web UI（PWA），无需 root、proot 或 glibc。最低要求 Android 10、仅支持 aarch64。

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

- 单文件自包含 .deb，经签名 APT 仓库一条命令安装，支持 stable/v1/dev 三渠道
- 每小时自动跟随上游发版（stable 与 dev 各自触发构建）
- 内嵌 Rune Web UI（PWA），opencode serve 离线可用
- bun-pty 为 Bionic 重建，终端 PTY 会话可用

## 适用场景

- 在 Android 手机 Termux 中直接运行终端 AI 编码代理
- 在无 root、无 proot 的环境下获得原生 Bionic 构建
- 通过浏览器 PWA 在手机上使用 Web UI 与 TUI 并行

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 40 --> 65
    line [42, 46, 49, 50, 51, 52, 53, 55, 57, 59, 60, 61, 62, 63, 62]
```

2026-11-24 42 → 2026-12-23 62（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `9c10d733b9ed` · [字段定义](../../DATASET.md)*
