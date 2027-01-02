# gmen1057/fitness-coach

⭐ 12 · Python · MIT · 推送 2026-06-16 · [GitHub](https://github.com/gmen1057/fitness-coach) · 个人维护

**开源 AI 健身教练：多模型接入的对话式训练计划与进度追踪**

前后端分离的 AI 健身教练应用：FastAPI + PostgreSQL/pgvector 后端、Next.js PWA 前端，通过对话界面生成个性化训练计划、追踪进度与连续打卡。核心机制是 27 个 MCP 工具（按基础、CRUD、批量、图知识库、RAG 等分类，支持 asyncio 并行执行），配合 NetworkX 或 Neo4j 图结构记录动作关系与进阶路径，并支持伤害规避、血液指标记录与可选 RAG 长期记忆。Docker Compose 一键部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个 MCP 工具覆盖计划创建、追踪与批量生成，asyncio 并行执行
- 图知识库记录动作替代、进阶与肌肉映射（NetworkX 或 Neo4j）
- 多 AI 供应商：Gemini、Claude、GPT、自托管 Ollama
- 伤害追踪自动规避动作；血液指标记录辅助恢复判断

## 适用场景

- 让 AI 教练生成并持续调整个性化训练计划
- 在受伤等身体限制下自动规避相关动作
- 追踪训练统计、连续记录与恢复状态

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: Open-source AI fitness coach with multi-provider support. Build personalized workout plans, track progress, and get 
> L14: - **27 MCP Tools**: Comprehensive workout management with parallel execution
> L24: - **Docker Ready**: Production-grade containerized deployment

## 星数曲线

```mermaid
xychart-beta
    title "gmen1057/fitness-coach 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-12 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `70c199e5ab14` · [字段定义](../../DATASET.md)*
