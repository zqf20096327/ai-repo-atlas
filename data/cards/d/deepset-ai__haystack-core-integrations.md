# deepset-ai/haystack-core-integrations

⭐ 220 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/deepset-ai/haystack-core-integrations) · [官网](https://haystack.deepset.ai) · 组织维护

**deepset 维护的 Haystack 集成包集合：扩展文档存储、生成器等组件**

由 deepset 维护的集成仓库，为 Haystack 框架提供独立发布的 PyPI 组件包，类型覆盖 Document Store、Generator、Embedder、Ranker、Converter、Web Search、Tracer、Tool、Memory、Evaluator 等。每个集成自包含，安装、用法与支持信息见各自 README；开发者用 hatch 创建新集成并运行测试。Inventory 表列出各包状态，部分包标记 Archived 并给出替代指引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数十个独立 PyPI 集成包，覆盖文档存储、生成器、嵌入、转换、追踪等类型
- 每个集成自包含，独立 README 说明安装、用法与支持
- hatch 管理隔离 Python 环境并运行测试套件
- Inventory 表标注包状态，含 Archived 包与替代指引

## 适用场景

- 为 Haystack 管道接入各家模型生成器与嵌入器
- 为 Haystack 接入 Chroma、Elasticsearch、Pinecone、pgvector 等文档存储
- 开发并测试新的 Haystack 集成组件

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: This repository contains integrations to extend the capabilities of Haystack. The code in this repo is maintained by
> L26: |Package|Type|PyPi Package|Status|Coverage (unit tests)|Coverage (combined)|

## 星数曲线

```mermaid
xychart-beta
    title "deepset-ai/haystack-core-integrations 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 212 --> 221
    line [213, 214, 215, 216, 217, 218, 220, 220]
```

2026-12-03 213 → 2027-01-01 220（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2bd3c819e7aa` · [字段定义](../../DATASET.md)*
