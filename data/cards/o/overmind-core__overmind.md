# overmind-core/overmind

⭐ 827 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/overmind-core/overmind) · [官网](https://overmindlab.ai) · 组织维护

**为 AI Agent 团队持续用生产数据微调与评测模型**

面向构建 AI Agent 的开发者/团队的 LLMOps 平台：扫描 agent 代码库生成能力图谱，将生产 trace 或上传数据集转化为版本化评测与训练数据，按自定义指标微调模型并经统一 OpenAI 兼容 API 提供推理，权重可下载/回滚。含 OpenTelemetry 可观测采集与打分、Eval 模块、供 Cursor/Claude Code 等编码代理接入的 MCP server。SDK/CLI 走 pip，平台可托管或 Docker 自托管（需 Postgres、Redis、Modal、AWS、HF 凭据）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从生产 trace 生成版本化数据集并持续微调自有模型
- OpenTelemetry trace 采集并按能力打分
- MCP server 提供数据集/评测/训练/部署工具链
- 训练模型与前沿模型统一于 OpenAI 兼容 API

## 适用场景

- 用生产 trace 持续改进自己 Agent 的模型
- 按能力定义评测指标并做在线与批量评估
- 在自有网络内自托管训练平台与数据

## 场景标签

`LLM 可观测性` `模型评测` `微调` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L18: Point it at your agent's codebase and it turns production traces (or any dataset) into a fine-tuned model, benchmar
> L25:  Observability OpenTelemetry traces, scored as they arrive and matched to the capability that produced them.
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `43d6839b3c3c` · [字段定义](../../DATASET.md)*
