# AgentToolkit/altk-evolve

⭐ 146 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AgentToolkit/altk-evolve) · [官网](https://agenttoolkit.github.io/altk-evolve/) · 组织维护

**让 AI agent 从历史轨迹中沉淀可复用经验指南的记忆层**

Evolve 将 agent 过往执行轨迹转换为可复用的 guideline，供后续任务检索使用，不改变模型权重。提供两种形态：Lite 版以插件形式接入 Claude Code、Codex 等既有 agent 助手；完整版通过 MCP server 集成工具，使用向量存储做记忆、LLM 做冲突消解，并支持 guideline 归并与聚类。README 列出 AppWorld、τ²-bench 上的基准结果。需 Python 3.12+，向量检索需安装 fastembed 或 pgvector 等可选后端，API 无鉴权仅建议本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将轨迹转为可复用 guideline，通过 MCP server 提供检索类工具
- LLM 冲突消解与 guideline 归并，保留支持计数与来源溯源
- Lite 版以插件形态接入 Claude Code 与 Codex
- 向量后端可选 pgvector、Milvus，默认文件系统文本匹配

## 适用场景

- 为客服类 agent 积累可检索的任务经验指南
- 在不微调模型的前提下提升 agent 任务完成率
- 为多命名空间团队管理共享与私有的 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Evolve helps AI agents learn from experience. It turns past trajectories into reusable guidelines that help agents 
> L14: The Lite version is designed to effortlessly slot into existing agent assistants like Claude Code and Codex. The fu
> L170: **Available tools:**

## 星数曲线

```mermaid
xychart-beta
    title "AgentToolkit/altk-evolve 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 141 --> 147
    line [142, 143, 144, 145, 146, 146]
```

2026-11-20 142 → 2026-12-19 146（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `647afc61d284` · [字段定义](../../DATASET.md)*
