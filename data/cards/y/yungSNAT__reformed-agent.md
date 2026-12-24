# yungSNAT/reformed-agent

⭐ 1,149 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yungSNAT/reformed-agent) · [官网](https://duguid.com.au/reformed-agent) · 个人维护

**无需 Python/Node 的 Rust 自主 agent 运行时**

基于 Hermes Agent 的 Rust 移植版，以命令行工具、聊天平台网关和桌面应用三种形态运行；安装为 Rust 原生二进制，不需要 Python 或 Node.js 运行时，目标是与上游 hermes-agent 功能对等。提供可靠性、安全与操作者管控机制，发布物经 SHA256SUMS 校验与 cosign 签名，支持 Linux/macOS/Windows 多架构预编译包、容器镜像、Homebrew 与 cargo 源码构建，v0.23.0 起提供 MSI/DMG/AppImage 桌面安装包。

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

- 安装为 Rust 二进制，无 Python/Node.js 运行时依赖
- 支持 x86_64/aarch64/armv7/i686/riscv64 多架构预编译包与容器镜像
- 发布物带 SHA256 校验、cosign 签名与构建来源证明
- CLI、网关（gateway run）与桌面应用（MSI/DMG/AppImage）三种运行形态

## 适用场景

- 在无 Python/Node 环境的单板机或容器里运行自主 agent
- 通过网关保持 agent 任务在后台持续运行
- 对供应链安全有要求的团队：校验签名与构建证明后安装

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L11: Install · Use · Against Hermes Agent · Against OpenClaw · Status · Footprint · What Reformed changes · Documentatio
> L167: "$HOME/.local/bin/reformed" gateway run

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 1263
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848, 874, 877, 888, 892, 899, 1146, 1149]
```

2026-11-25 6 → 2026-12-24 1,149（+1,143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `842a54b7778a` · [字段定义](../../DATASET.md)*
