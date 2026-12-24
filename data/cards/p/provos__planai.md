# provos/planai

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/provos/planai) · 个人维护

**给开发者提供的图式任务自动化框架，融合传统计算与 LLM**

PlanAI 是一个基于图架构的任务自动化框架：以 TaskWorker 为节点构建动态工作流，将常规计算（如 API 调用）与 LLM 驱动的操作（含 RAG）混合编排，通过 Pydantic 校验保证输入输出类型一致，按类型感知在节点间路由数据，并跟踪每条 Task 的来源谱系以支持调试。附带可视化编辑器 PlanAIEditor（pip 安装的独立包）、实时监控 Dashboard 与缓存、多任务汇合等高级特性，以 Python 3.10+ 库形式发布在 PyPI，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图式架构编排 TaskWorker，混合传统计算与 LLM/RAG 操作
- Pydantic 类型校验与类型感知数据路由，任务来源谱系追踪
- 配套可视化编辑器 PlanAIEditor 与实时监控 Dashboard
- 支持多 LLM 提供商接入与自动 Prompt 优化

## 适用场景

- 构建需要传统代码与 LLM 步骤混合的多步工作流
- 从教材内容批量生成问答对等数据集
- 用本地 Ollama 运行 Deep Research 类调研流水线
- 在开发调试中实时监控图执行状态

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **PlanAI** is an innovative system designed for complex task automation through a sophisticated graph-based architec
> L16: - **Hybrid TaskWorkers**: Combine conventional computations (e.g., API calls) with powerful LLM-driven operations, 
> L115: - Integrating with various LLM providers (OpenAI, Ollama, etc.)

## 星数曲线

```mermaid
xychart-beta
    title "provos/planai 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-25 54 → 2026-12-24 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8d6c92c1b0f4` · [字段定义](../../DATASET.md)*
