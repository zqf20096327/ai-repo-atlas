# thePM001/AEP-agent-element-protocol

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**为 AI agent 提供确定性输出管控与治理的协议库**

AEP 是一个参考协议库，以本地 Base Node 内核为核心：agent 的每个提议动作被封装为加密签名消息，经验证墙集合统一裁决，deny 为默认，仅合规输出被执行；控制机制前置到接口、工作流、REST API、事件系统、基础设施与智能合约等可触面。由 20 个组件构成（含沙箱执行、审计账本、模型网关、策略语言），部分组件标注为 Partial 或 Standalone/Early。安装以 Docker 为主，另支持向 Claude Code/Cursor/Codex 注入治理配置。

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

- 本地 Base Node 内核对每个 agent 动作做密封胶囊裁决，默认拒绝
- 15 道验证墙单次通过判定，deny 列出全部关闭墙及原因
- 含 SQLite 运行时账本、RFC 6962 Merkle 审计层与 gVisor 命令沙箱
- 模型网关组件对多提供商的模型调用做流式检查

## 适用场景

- 约束 coding agent 只能通过受扫描的草稿修改仓库
- 拦截违反策略的 agent 工具调用与 API 动作
- 对 agent 命令在 gVisor 沙箱中按策略执行并留审计记录

## 场景标签

 · 领域:LLM 基础设施/agent 治理

## 证据(README 行号)

> L20: AEP (Agent Element Protocol) is an advanced deterministic mechanism for total control of AI output. An agent does n
> L48: AEP 2.9 is a reference protocol library: a set of working components a builder attaches to a system. The Base Node 
> L98: |17|Model Gateway|Active - Hardening|88 %|The governed route for model calls to several providers, with checks on t

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-26"]
    y-axis "stars" 10 --> 41
    line [12, 25, 32, 36, 38, 39, 39]
```

2026-11-27 12 → 2026-12-26 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bf04abd45700` · [字段定义](../../DATASET.md)*
