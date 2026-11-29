# GZX2211/dsh-Visual-Workflow

⭐ 81 · TypeScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/GZX2211/dsh-Visual-Workflow) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的可视化 Agent 编排平台**

以 DSH 插件形式运行的可视化 Agent 编排平台，将工作流、Agent Team、元编排、人类在环与组织记忆组合在同一工作台。支持固定 Workflow 与 Agent 自主调整组织结构两种方式，运行中可实时干预、断点续跑；子代理节点可独立配置 system prompt、模型、工具组合与迭代上限；可一键发布为 OpenAI 兼容 REST API 服务；数据库节点支持 SQLite 与 MySQL/PostgreSQL 及向量检索；提供定时触发、经验入库与召回机制。需 DeepSeek Harness 0.2.1-rc.2 宿主，经 dsh plugin 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 元编排：根据任务生成、调整组织结构并通过反馈持续演化
- 人类在环实时调整：编排器实时感知拓扑变化，运行中可观察可纠偏
- 双模式：流程编排模式与 OpenAI 兼容 REST API 服务模式
- 经验入库/召回/评价工具（wf_experience_*）与组织资产管理

## 适用场景

- 设计并运行多 Agent 协作的长流程工作流
- 把工作流一键发布为 API 服务接入外部应用
- 通过暂停节点在关键步骤进行人工审查
- 连接知识库做检索增强的任务编排

## 场景标签

`多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L1: 可视化 Agent 编排平台
> L3:  基于 DeepSeek Harness 打造的可视化 Agent 编排平台
> L20: 项目将 **工作流（Workflow）、智能体团队（Agent Team）、元编排（Meta-Orchestration）、人类在环（Human-in-the-loop）和组织记忆（Organizational Memory）**

## 星数曲线

```mermaid
xychart-beta
    title "GZX2211/dsh-Visual-Workflow 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-29"]
    y-axis "stars" 52 --> 83
    line [54, 56, 58, 59, 54, 65, 66, 68, 69, 71, 72, 75, 76, 79, 80, 81, 81]
```

2026-10-27 54 → 2026-11-29 81（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `07dc9c9cb489` · [字段定义](../../DATASET.md)*
