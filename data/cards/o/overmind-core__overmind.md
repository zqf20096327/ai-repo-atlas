# overmind-core/overmind

⭐ 828 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/overmind-core/overmind) · [官网](https://overmindlab.ai) · 组织维护

**用生产 traces 持续微调与评估 AI agent 的训练平台**

Overmind 由 SDK/CLI（MIT）与平台（AGPL-3.0，可自托管）组成：扫描 agent 代码库生成能力图谱，将生产 traces 或数据集转为版本化评估与训练数据，按自定义评估指标微调模型，并通过统一的 OpenAI 兼容 API 提供推理，权重可下载或回滚。面向运行 AI agent 并希望持续改进其表现的开发团队，无需自建 ML 基础设施。提供 OpenTelemetry 观测、MCP server 接入 Cursor/Claude Code 等编码 agent，以及 REST API 与 Console。自托管需配置 OpenRouter、Modal、AWS、Hugging Face 等密钥并部署 Modal worker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从生产 traces 构建版本化数据集并按能力进行微调训练
- 统一 OpenAI 兼容 API 服务微调与前沿模型，权重可下载
- MCP server 提供覆盖观测、数据集、评估、训练的工具链
- 支持 OpenTelemetry 接入及 Langfuse/LangSmith/Braintrust/Galileo trace 同步

## 适用场景

- 用生产流量持续微调自己的 agent 并对照评估指标验证
- 将 agent traces 变成可版本管理的评估与训练数据集
- 在自托管环境内保留 traces 与训练数据

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: **Overmind continuously trains & improves your agents, with data from your production traces**
> L18: Point it at your agent's codebase and it turns production traces (or any dataset) into a fine-tuned model, benchmar
> L110: Overmind ships an MCP server at `/api/mcp/` with tools, resources and prompts for the platform's agent workflows. 

## 星数曲线

```mermaid
xychart-beta
    title "overmind-core/overmind 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 786 --> 830
    line [789, 792, 795, 802, 803, 804, 803, 805, 810, 811, 810, 813, 816, 815, 816, 818, 819, 820, 822, 823, 822, 826, 827]
```

2026-11-27 789 → 2026-12-26 827（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9a8a34cbb4e5` · [字段定义](../../DATASET.md)*
