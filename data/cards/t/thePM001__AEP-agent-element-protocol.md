# thePM001/AEP-agent-element-protocol

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**为 AI agent 提供确定性零信任输出管控与治理协议**

AEP 是一套面向 agentic 系统的治理协议库：在 agent 与其可触达的接口（REST API、工作流、事件系统、IaC、智能合约等）之间放置本地内核（Base Node），agent 的每个动作以加密签名的 capsule 提交，经 Unified Validation Envelope 的 15 项检查与 Admit Gate 单次判定，默认拒绝（deny），仅合规输出被执行，并写入 hash 链审计账本。包含 20 个协议组件（Scanners、Economics、AgentMesh、Model Gateway、TLA+ 形式化模型等），各组件在 README 中标注了 Active-Hardening 到 Prototype/Unwired 的成熟度刻度。提供 Docker 部署与 Rust 源码构建，兼容 Claude Code/Cursor/Codex 编码 agent。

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

- Base Node 本地内核对所有 agent 输出做先校验后执行准入
- capsule 加密封装 + 15 面墙单次判定 + 默认 deny
- gVisor 沙箱运行 agent 主机命令，SQLite hash 链审计账本
- 20 个协议组件附成熟度刻度（Active-Hardening 至 Prototype/Unwired）

## 适用场景

- 为执行 API 调用或资金操作的 agent 系统加策略准入层
- 对编码 agent 的仓库变更做受控草稿环境（EDE）
- 需要对 agent 动作留可验证审计链的合规场景

## 场景标签

 · 领域:AI agent 治理/安全基础设施

## 证据(README 行号)

> L20: AEP (Agent Element Protocol) is an advanced deterministic mechanism for total control of AI output. An agent does n
> L97: |17|Model Gateway|Active - Hardening|88 %|The governed route for model calls to several providers, with checks on t
> L119: ### Coding agents (Claude Code, Cursor, Codex)

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-08"]
    y-axis "stars" 10 --> 41
    line [12, 25, 32, 36, 38, 39, 39]
```

2026-11-27 12 → 2026-12-08 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `21b282579483` · [字段定义](../../DATASET.md)*
