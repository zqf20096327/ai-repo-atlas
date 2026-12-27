# yungSNAT/reformed-agent

⭐ 1,152 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护 · 中文 README

**无需 Python/Node 的 Rust 自主 agent 运行时，CLI 与聊天平台运行**

基于 Hermes Agent 的 Rust 移植版自主 agent 运行时，以命令行或聊天平台网关方式运行，安装为 Rust 原生二进制，不依赖 Python 或 Node.js，目标是与 NousResearch/hermes-agent 功能对等。提供可靠性、安全与运维监督控制，发布物带 SHA256 校验、cosign 签名与构建来源证明。分发形式覆盖预编译二进制、Homebrew、deb/rpm、容器镜像、cargo 源码安装，v0.23.0 起提供桌面应用（MSI/DMG/AppImage）。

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

- 安装为 Rust 二进制，运行无需 Python 或 Node.js 运行时
- 发布物带 SHA256SUMS 校验、cosign 签名与构建来源证明
- 支持 CLI、共享网关与桌面应用（含窗口关闭后继续运行回合）
- 提供 reformed update 原地更新与签名验证机制

## 适用场景

- 在无 Python/Node 环境的机器或单板计算机上运行 agent
- 通过聊天平台网关接入消息渠道的本地优先 agent
- 需要可验证供应链的自主 agent 部署

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L11: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentatio

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 1266
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149, 1152, 1151, 1152]
```

2026-11-28 6 → 2026-12-27 1,152（+1,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8c448dc0e9c3` · [字段定义](../../DATASET.md)*
