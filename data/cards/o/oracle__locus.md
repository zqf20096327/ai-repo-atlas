# oracle/locus

⭐ 29 · Python · UPL-1.0 · 推送 2026-12-22 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**Oracle 出的多智能体编排 SDK：每个动作前置准入门**

Python 编写的多智能体编排 SDK，围绕一个 Agent 类提供八种组合形态（管道、编排器、群集、移交、状态图、辩论、路由、A2A），并内置工具、记忆、RAG、护栏、OpenTelemetry 可观测性与 checkpoint 后端。核心机制是 admit() 准入门：所有有副作用的操作须通过 ControlPolicy 后才执行，记录哈希链审计轨迹。原生对接 OCI Generative AI 与 Oracle Database 26ai，其他模型后端均为可选 extra。Python 3.11–3.14，UPL-1.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- admit()/approve() 准入门配合哈希链审计轨迹
- 八种多智能体形态运行同一 Agent 类与事件流
- OCI GenAI 模型 id 路由，新模型无需发版（day 0）
- Oracle 26ai 向量搜索、checkpoint 与长期记忆内置

## 适用场景

- 退款、部署、授权等操作需人工审批后才执行
- 通过一个 OCI 配置调用多家模型，无需逐家管理 key
- 在 Oracle Database 26ai 上做文档 RAG
- 对智能体做离线单测与攻击性评估并接入 CI

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6:  One <code>Agent</code> class, eight ways to combine agents, Oracle Cloud underneath. Around the model, the agentic 
> L162: |**Guardrails and the admission gate**|Input, output and tool-call guardrails, steering (LLM-as-judge), trace hygi

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20 --> 30
    line [21, 22, 24, 25, 26, 28, 29]
```

2026-12-09 21 → 2026-12-23 29（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `28a6462a1670` · [字段定义](../../DATASET.md)*
