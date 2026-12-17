# overmind-core/overmind

⭐ 816 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/overmind-core/overmind) · [官网](https://overmindlab.ai) · 组织维护

**面向 agent 开发者的持续训练平台：用生产 trace 微调与评测模型**

面向 agent 开发者的持续改进平台：扫描 agent 仓库生成能力图谱，将生产 trace 或上传数据转为版本化评测与训练数据集，按自定义 eval 指标微调模型，并经统一 OpenAI 兼容 API 提供推理，权重可下载、回滚。通过 pip 安装的 SDK/CLI、Console、REST API 与 MCP 服务器（对接 Cursor、Claude Code、OpenCode、Codex）使用；支持托管与自托管两种形态，自托管由 make up 启动 Postgres、Redis、Celery、Grafana 等栈，微调与服务依赖 Modal workers 及 OpenRouter、AWS、Hugging Face 等密钥。SDK 为 MIT，平台为 AGPL-3.0 并提供商业许可。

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

- 生产 trace 自动转为版本化评测/训练数据集并按能力打分
- MCP 服务器集成 Cursor/Claude Code/OpenCode/Codex 工作流
- OpenTelemetry 追踪接入，Langfuse/LangSmith/Braintrust/Galileo 连接器同步
- 自托管与托管同代码；模型权重可下载与回滚

## 适用场景

- 为生产环境的 agent 持续收集 trace 并微调自有模型
- 按能力定义 eval 指标做在线与批量评测
- 在自有网络内自托管 trace 与训练数据平台

## 场景标签

`LLM 可观测性` `模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L14: **Overmind continuously trains & improves your agents, with data from your production traces**
> L18: Point it at your agent's codebase and it turns production traces (or any dataset) into a fine-tuned model, benchmar
> L110: Overmind ships an MCP server at `/api/mcp/` with tools, resources and prompts for the platform's agent workflows. 

## 星数曲线

```mermaid
xychart-beta
    title "overmind-core/overmind 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 755 --> 821
    line [760, 761, 764, 770, 772, 776, 781, 789, 792, 795, 802, 803, 804, 803, 805, 810, 811, 810, 813, 816, 815, 815]
```

2026-11-18 760 → 2026-12-17 815（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d6bb9934804f` · [字段定义](../../DATASET.md)*
