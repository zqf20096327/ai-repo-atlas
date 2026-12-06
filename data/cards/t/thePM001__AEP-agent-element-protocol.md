# thePM001/AEP-agent-element-protocol

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**给 AI agent 提供确定性零信任输出管控的治理协议库**

AEP v2.9 是一套参考协议库，由 Base Node 本地内核等 20 个组件组成：agent 的每个动作（工具调用、API 请求、工作流、资金操作）先封装为加密签名的 capsule，经 Unified Validation Envelope 的 15 道墙与 Admit Gate 单遍裁决，默认拒绝，仅放行合规输出；附审计账本、gVisor 沙箱、策略语言 GAP、模型网关等组件。面向构建 agent 系统的开发者。提供 Docker Compose 与 Rust 源码构建两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Base Node 内核在动作执行前裁决 agent 输出，违反策略即拒绝
- 动作经加密签名 capsule 传输，15 道验证墙单遍判定，缺省拒绝
- Rust CAW 将 agent 命令运行于 gVisor 沙箱
- 含 SQLite 运行时账本与 Merkle 证明审计层（Evidence Ledger）

## 适用场景

- 为 agent 系统加一层输出管控，拦截违规工具调用与 API 操作
- 需要可审计的 agent 动作记录与防重放机制
- 在沙箱中运行 agent 的主机命令
- 为 coding agent（Claude Code/Cursor/Codex）配置治理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L48: AEP 2.9 is a reference protocol library: a set of working components a builder attaches to a system. The Base Node 
> L138: **What it is:** The Base Node is the governance kernel of AEP. It runs on your own machine as one daemon and no ac

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 10 --> 41
    line [12, 25, 32, 36, 38, 39, 39]
```

2026-11-27 12 → 2026-12-06 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `81a96a94588f` · [字段定义](../../DATASET.md)*
