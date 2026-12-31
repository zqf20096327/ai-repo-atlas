# ThirdKeyAI/Symbiont

⭐ 59 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ThirdKeyAI/Symbiont) · [官网](https://docs.symbiont.dev) · 组织维护 · 中文 README

**带策略治理、身份与审计的 Rust AI agent 运行时**

Symbiont 是一个 Rust 编写的生产级 agent 运行时，在显式的策略、身份与审计控制下执行 AI agent 与工具调用。核心机制包括：内置 DSL 与 Cedar 授权做策略执行、SchemaPin 对 MCP 工具做密码学验证、AgentPin ES256 域锚定身份、Docker/gVisor/Firecracker 沙箱隔离、哈希链防篡改审计日志，以及策略要求时的人工审批门。它是 Open Agent Trust Stack（OATS）规范的参考实现，提供 CLI、Docker 镜像与 crates.io 安装。Windows 不支持治理执行；完全跨入口点的遏制尚未建立。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Cedar 策略门在推理循环中 fail-closed 拦截工具调用
- SchemaPin 工具验证 + AgentPin ES256 agent 身份
- Docker/gVisor/Firecracker 三级沙箱按 agent 选择
- 哈希链 Ed25519 签名的防篡改审计日志

## 适用场景

- 让 agent 在带审批边界与审计要求的环境中执行敏感操作
- 用 Cedar 策略限制 agent 可调用的工具与权限
- 对不可信 MCP 工具做密码学验证后再执行
- 本地运行多 agent 编排并保留完整审计记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Policy-governed agent runtime for production.**
> L25: Symbiont is a Rust-native runtime for executing AI agents and tools under explicit policy, identity, and audit cont
> L38: Most agent frameworks focus on orchestration. Symbiont focuses on what happens when agents need to run in real envi

## 星数曲线

```mermaid
xychart-beta
    title "ThirdKeyAI/Symbiont 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-16", "2026-12-26", "2026-12-31"]
    y-axis "stars" 57 --> 61
    line [58, 59, 60, 59, 59]
```

2026-12-02 58 → 2026-12-31 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `27ae695cee6a` · [字段定义](../../DATASET.md)*
