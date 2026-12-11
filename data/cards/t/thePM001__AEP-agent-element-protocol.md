# thePM001/AEP-agent-element-protocol

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/thePM001/AEP-agent-element-protocol) · [官网](https://aep.newlisbon.agency) · 个人维护

**给 AI agent 加确定性零信任输出管控的治理协议**

AEP v2.9 是一个参考协议库：agent 的每次输出（工具调用、API 调用、资金操作、基础设施变更）先封装为加密签名 capsule，经 Base Node 内核的 Unified Validation Envelope 与 Admit Gate 按 15 道 wall 判定，默认拒绝，仅放行合规动作；host 命令在 gVisor 沙箱中执行，并有 SQLite 账本与审计层。面向需要约束 agent 行为的开发者，以 Docker 镜像或 Rust 源码构建提供，含 CLI、20 个组件与就绪度分级标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- capsule 密封签名 + 默认拒绝的确定性准入判定
- Rust CAW 将每条 host 命令运行在 gVisor 沙箱内
- Evidence Ledger 提供 Merkle 一致性证明与签名见证
- Claude Code/Cursor/Codex 的 aep init 一键接入治理

## 适用场景

- 为编码 agent（Claude Code/Cursor/Codex）加一道动作审批与审计层
- 限制 agent 对 REST API、基础设施或资金操作的越权输出
- 在沙箱中隔离运行 agent 的 host 命令并留存审计日志

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: AEP (Agent Element Protocol) is an advanced deterministic mechanism for total control of AI output. An agent does n
> L48: AEP 2.9 is a reference protocol library: a set of working components a builder attaches to a system. The Base Node 

## 星数曲线

```mermaid
xychart-beta
    title "thePM001/AEP-agent-element-protocol 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-11"]
    y-axis "stars" 10 --> 41
    line [12, 25, 32, 36, 38, 39, 39]
```

2026-11-27 12 → 2026-12-11 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `49cb0eaa979c` · [字段定义](../../DATASET.md)*
