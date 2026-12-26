# GZX2211/dsh-Visual-Workflow

⭐ 87 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/GZX2211/dsh-Visual-Workflow) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的可视化 Agent 编排平台插件**

以 DeepSeek Harness 插件形式安装的可视化编排工作台，将固定 Workflow、Agent Team、元编排、人类在环与组织记忆组合在同一画布中。节点分为父代理、子代理、任务、数据库、阶段、团队等类型，支持独立配置 system prompt、模型、工具组合与迭代上限；父代理通过 wf_run_node 等工具自主推进流程。提供流程编排与 API 服务两种模式，后者可发布为 OpenAI 兼容的 REST 服务。数据持久化于 ~/.dsh/visual-workflow/，仅提供 Windows 安装流程，且要求宿主版本 0.3.0-rc.3。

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

- Agent 元编排：根据任务生成、调整组织结构，并通过经验反馈入库（wf_experience_* 工具）
- 人类在环：运行中修改流程后编排器实时感知并动态调整，画布与编排保持一致
- 双模式：流程编排模式支持断点续跑；API 服务模式一键发布 OpenAI 兼容 REST 服务
- 数据库节点支持 SQLite/MySQL/PostgreSQL，内置向量检索并降级 BM25

## 适用场景

- 拖拽节点设计多 Agent 工作流并在运行中实时干预纠偏
- 把编排好的流程发布为 API 服务接入外部应用
- 将多个角色节点组成 Agent Team 协作完成任务
- 连接本地或服务器数据库作为知识库供代理检索

## 场景标签

`多智能体` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  基于 DeepSeek Harness 打造的可视化 Agent 编排平台
> L54:  - 将多个角色节点拖入团队卡片，连通官方 Agent team 机制，将自定义配置连通 teammate，可精确控制其协作行为，使用模型，工具组等，runtime 和协调工具由官方机制负责。
> L199: dsh plugin --profile web add "github:GZX2211/dsh-Visual-Workflow#main"

## 星数曲线

```mermaid
xychart-beta
    title "GZX2211/dsh-Visual-Workflow 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 79 --> 88
    line [80, 81, 82, 83, 84, 86, 87, 86, 87, 87]
```

2026-11-27 80 → 2026-12-26 87（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6efd587d8bee` · [字段定义](../../DATASET.md)*
