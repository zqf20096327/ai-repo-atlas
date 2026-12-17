# yungSNAT/reformed-agent

⭐ 848 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yungSNAT/reformed-agent) · 个人维护

**Rust 实现的自主 Agent 运行时：CLI 与聊天平台运行，免 Python/Node.js**

基于 Hermes Agent 的 Rust 移植，目标与上游 NousResearch/hermes-agent 功能对齐；以 Rust 二进制形式分发，运行无需 Python 或 Node.js（上游源码安装器需 Python 3.14、Node.js、ripgrep、FFmpeg 等）。提供 CLI、容器镜像、桌面应用（MSI/DMG/AppImage）多种形态，支持树莓派等单板机，并内置发布物签名校验（cosign）、SHA256 校验、构建溯源验证与带签名验证的就地更新机制。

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

- 单二进制运行，免 Python/Node.js 运行时依赖
- 发布物带 SHA256SUMS、cosign 签名与构建溯源验证
- 支持 CLI、容器镜像与桌面应用（MSI/DMG/AppImage）
- 覆盖 x86_64/aarch64 及 armv7、riscv64 等多架构

## 适用场景

- 在单板机或低依赖环境运行自主 Agent
- 通过聊天平台接入 Agent 网关
- 需要发布物签名与溯源校验的部署场景

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: Reformed Agent is a Rust-first autonomous agent runtime based on Hermes Agent that you run from the command line or
> L14: ## Install
> L172: ### Desktop app

## 星数曲线

```mermaid
xychart-beta
    title "yungSNAT/reformed-agent 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 932
    line [6, 7, 8, 241, 298, 329, 364, 529, 530, 531, 572, 848]
```

2026-11-25 6 → 2026-12-17 848（+842）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `e34e1278e2df` · [字段定义](../../DATASET.md)*
