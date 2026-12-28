# overmind-core/overmind

⭐ 830 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/overmind-core/overmind) · [官网](https://overmindlab.ai) · 组织维护

**用生产 trace 持续微调与评测 agent 的训练平台**

面向 agent 开发者的持续训练平台：扫描 agent 代码库生成能力图谱，将 OpenTelemetry 生产 trace 或上传数据集转为版本化评测与训练数据，按能力定义 eval 指标，产出可下载权重的微调模型，并经统一的 OpenAI 兼容 API 提供。通过 pip 安装的 SDK/CLI（MIT）接入，平台 AGPL-3.0 可自托管，依赖 Postgres/Redis/Modal/AWS；MCP 服务器供 Cursor、Claude Code 等 coding agent 以命令驱动全流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生产 trace 自动打分并匹配到产生它的能力
- trace/数据集→微调模型→与生产指标基准对比
- 统一 OpenAI 兼容 API 同时服务训练模型与前沿模型
- MCP 服务器提供覆盖项目/评测/训练的工具链与工作流 prompt

## 适用场景

- 把 agent 生产日志转成可训练数据集并微调自有模型
- 按能力定义评测指标并在线上 trace 与批量数据上度量
- 自托管平台把 trace 与训练数据留在内网
- 通过 coding agent 用 /overmind 命令迭代 prompt 与模型

## 场景标签

`模型评测` `微调` · 领域:评测与运维

## 证据(README 行号)

> L14: **Overmind continuously trains & improves your agents, with data from your production traces**
> L18: Point it at your agent's codebase and it turns production traces (or any dataset) into a fine-tuned model, benchmar
> L110: Overmind ships an MCP server at `/api/mcp/` with tools, resources and prompts for the platform's agent workflows. 

## 星数曲线

```mermaid
xychart-beta
    title "overmind-core/overmind 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 792 --> 833
    line [795, 802, 803, 804, 803, 805, 810, 811, 810, 813, 816, 815, 816, 818, 819, 820, 822, 823, 822, 826, 827, 828, 830]
```

2026-11-29 795 → 2026-12-28 830（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ab14e21c3b7e` · [字段定义](../../DATASET.md)*
