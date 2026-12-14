# yungSNAT/reformed-agent

⭐ 531 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**无 Python/Node 依赖的 Rust 命令行自主 Agent 运行时**

基于 Hermes Agent 的 Rust 移植版，以命令行或聊天平台方式运行，安装为 Rust 二进制，不需要 Python 或 Node.js 运行时。目标是与上游 NousResearch/hermes-agent 功能对齐，并包含可靠性、安全与运维监控相关的控制机制；上游源码安装器会额外引入 Python 3.14、Node.js、npm、pnpm、ripgrep 与 FFmpeg，而调用外部程序的工具（如视频处理的 FFmpeg、部分 MCP 服务器的 npx）仍需要相应依赖。提供预编译二进制、deb/rpm 包、Homebrew、桌面应用（MSI/DMG/AppImage）与 Docker Compose 网关等多种分发形式，发布物带 SHA256 校验与 cosign 签名验证。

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

- 安装为 Rust 二进制，运行无需 Python 或 Node.js
- 发布物经 SHA256SUMS 校验，支持 cosign 签名与构建来源证明验证
- 提供 CLI、桌面应用（MSI/DMG/AppImage）与 Docker Compose 网关
- 内置 `reformed update` 原地更新，验证签名并原子替换二进制

## 适用场景

- 在命令行运行自主 Agent 而不安装 Python/Node 环境
- 通过聊天平台接入并运行 Agent 会话
- 需要带签名验证与更新管控的 Agent 部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L97: From v0.23.0, download the desktop installer for your platform from

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 583
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 531]
```

2026-11-25 6 → 2026-12-14 531（+525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `de309a204f10` · [字段定义](../../DATASET.md)*
