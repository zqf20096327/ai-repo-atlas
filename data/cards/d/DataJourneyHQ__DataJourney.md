# DataJourneyHQ/DataJourney

⭐ 94 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/DataJourneyHQ/DataJourney) · [官网](https://datajourneyhq.com/) · 组织维护

**教开发者组装 AI 数据产品的开源学习工具包**

DataJourney 是一个 design-first 的开源工具包，用于学习如何将数据与 AI 组装成可用的数据产品。每个工作流都是 Pixi 任务，配有 DJ_explain CLI 提供的纯语言说明（摘要、前置条件、预期输出、常见错误）。工作流覆盖数据编目、profiling、RAG 检索（ChromaDB）、LLM 分析、FastHTML/Flask/Panel 界面、Dagster 编排与 LLM 评测。基础工作流无需凭证即可运行；模型调用类工作流需配置 GitHub Models 或 Hugging Face token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个工作流是一个 Pixi 任务，DJ_explain CLI 基于 JSON 目录提供纯语言说明
- RAG 路径演示 prepare context → retrieve → reason → explainable 流程，每次运行在内存中构建向量库
- 分层设计（Base/Tooling/Maintenance/Abstraction）覆盖数据、检索、界面、编排与评测
- 基础工作流无需凭证，AI 工作流通过 GitHub Models / Hugging Face token 调用托管模型

## 适用场景

- 学习数据、AI 与打包如何组合成一个可用系统
- 按工作流目录运行 RAG、语义检索、LLM 分析等可复现示例
- 通过改进工作流说明层完成首次开源贡献

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L20: DataJourney is a design-first open-source toolkit for learning how to assemble AI-powered data products.
> L26: - a learning environment for understanding AI and data system design

## 星数曲线

```mermaid
xychart-beta
    title "DataJourneyHQ/DataJourney 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 90 --> 95
    line [91, 92, 94, 94]
```

2026-11-13 91 → 2026-12-12 94（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ca6a6cbfc31d` · [字段定义](../../DATASET.md)*
