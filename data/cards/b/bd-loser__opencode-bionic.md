# bd-loser/opencode-bionic

⭐ 62 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**opencode 编程 Agent 的 Android/Termux 原生 Bionic 构建**

将开源终端 AI 编程 Agent opencode 移植到 Android/Termux（Bionic aarch64）的发行仓库：为 Bionic 重编 Bun 运行时与 opentui，打包为单个自包含 .deb，通过签名 apt 仓库分发 stable/v1/dev 三个渠道，上游发布后约一小时内自动构建。无需 root、proot 或 glibc，最低 Android 10。内置 Rune Web UI（`opencode serve` 浏览器访问，PWA 可加到主屏）。仅构建 aarch64，apt 池只保留各渠道最新版本，旧版本需 install.sh 或 release 资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 root/proot/chroot/glibc 的原生 Bionic 单文件 .deb
- stable/v1/dev 三渠道，上游发布后约一小时内自动构建
- 内嵌 Rune Web UI，可离线使用并作为 PWA 安装
- bun-pty 重写使终端 PTY 会话可用

## 适用场景

- 在 Android 手机上原生运行 AI 编程 Agent
- 在 Termux 中通过 apt 保持 opencode 自动更新
- 通过浏览器/PWA 在手机上使用 Web UI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > opencode, the open-source AI coding agent, running
> L137: An open-source, terminal-based AI coding agent — MIT-licensed and
> L148: This project assembles the three pieces that make opencode run on Bionic:

## 星数曲线

```mermaid
xychart-beta
    title "bd-loser/opencode-bionic 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 39 --> 64
    line [41, 42, 46, 49, 50, 51, 52, 53, 55, 57, 59, 60, 61, 62, 62]
```

2026-11-19 41 → 2026-12-18 62（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `97901f06d9b4` · [字段定义](../../DATASET.md)*
