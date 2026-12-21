# thePM001/AEP-agent-element-protocol

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**AI Agent 输出治理协议：未批准的模型动作不执行**

AEP v2.9 是一套确定性的 Agent 输出控制协议库：任何 Agent 提议的工具调用、API 请求、资金操作或基础设施变更都需封装为签名 capsule，经 Base Node 内核的统一验证（15 个 wall 检查、默认拒绝）后才执行；配套 gVisor 沙箱运行时、内容扫描器、审计账本与多组件架构（20 个主要组件，含准备度分级表）。面向构建 Agent 系统的开发者，提供 Docker 部署与源码构建，含 Claude Code/Cursor/Codex 的治理初始化命令。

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

- Agent 输出经 Base Node 准入裁决，未批准动作不成为实际执行
- capsule 加密签名传输，重复字节拒绝，默认 deny
- gVisor 沙箱内运行 Agent 宿主命令（CAW）
- 20 个组件含准备度分级：Active-Hardening/Partial/Standalone/Prototype

## 适用场景

- 为生产环境 Agent 限制可执行动作范围
- 要求 Agent 操作留有审计链与可验证证据的场景
- 在沙箱中运行 Agent 命令并扫描注入/密钥/敏感数据

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: AEP (Agent Element Protocol) is an advanced deterministic mechanism for total control of AI output. An agent does n
> L24: The control mechanism sits in front of interfaces, workflows, REST APIs, event systems, infrastructure as code, sma

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-21"]
    y-axis "stars" 10 --> 41
    line [12, 25, 32, 36, 38, 39, 39]
```

2026-11-27 12 → 2026-12-21 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `187ffe9fbe6c` · [字段定义](../../DATASET.md)*
