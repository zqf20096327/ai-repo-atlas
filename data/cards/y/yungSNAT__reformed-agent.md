# yungSNAT/reformed-agent

⭐ 531 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**自托管的 Rust 自主 AI agent 运行时：CLI/桌面/网关**

基于 Hermes Agent 的 Rust 移植，以 Rust 二进制安装，无需 Python 或 Node.js 运行时，可通过命令行或聊天平台运行自主 agent。提供终端与桌面应用、网关服务、MCP 支持、作用域内存、技能提案与零数据保留控制，并包含可靠性、安全性与运维监督机制。提供 Linux/macOS/Windows 预编译二进制、Homebrew、DEB/RPM 包与 Docker Compose，发布物带 SHA256 校验与 cosign 签名验证。以 MIT 许可发布，目标是与上游 hermes-agent 功能对齐。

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

- Rust 单二进制安装，无 Python/Node.js 运行时依赖
- 支持终端、桌面应用与网关服务三种运行形态
- MCP 协议、作用域内存与技能提案机制
- 发布物经 SHA256SUMS 与 cosign 签名验证，支持签名强制模式

## 适用场景

- 在本地自托管运行自主 AI agent
- 通过 CLI 或聊天平台接入 agent 工作流
- 需要零数据保留与运维监督控制的 agent 部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L8: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentation

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 583
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531]
```

2026-11-25 6 → 2026-12-13 531（+525）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `f4d7c7ada1a7` · [字段定义](../../DATASET.md)*
