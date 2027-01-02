# jamilerostami/Jamile_AI_RAG

⭐ 3 · Jupyter Notebook · 推送 2026-12-22 · [GitHub](https://github.com/jamilerostami/Jamile_AI_RAG) · 个人维护

**波斯语网站智能顾问的 RAG 问答系统**

基于 FastAPI、ChromaDB 与 OpenRouter 接入的 LLM 构建的波斯语检索增强问答系统，面向网站智能顾问场景。流程为：用户经 /chat 端点提问，生成查询嵌入，ChromaDB 检索相关文档并组装上下文，独立估计检索置信度；无上下文时返回后备回答并标记待审，否则由 LLM 生成答案，再经校验器对照上下文检查，结合置信度与校验结果决定是否标记待审。需配置 OpenRouter API key。README 自述校验器为启发式机制，端到端运行尚未验证，OpenRouter 请求存在 HTTP 403 问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模块化 RAG 流程：检索置信度估计 + 答案校验 + 待审标记机制
- 无上下文时返回后备响应并标记复查
- Pytest 自动化测试（自述 7 项通过）与 /docs API 文档
- 包含混合检索、别名检索、越界查询检测等实验 notebooks

## 适用场景

- 为波斯语网站搭建基于知识库的顾问问答后端
- 参考其检索置信度与答案校验的 RAG 工程实践
- 研究越界查询检测与检索策略的实验起点

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L8: A Persian Retrieval-Augmented Generation (RAG) system designed for an intelligent website consultant.
> L12: Jamile AI RAG is a Persian-language question-answering system that retrieves relevant information from a knowledge 
> L26: 7. Otherwise, the LLM generates an answer based on the retrieved context.

## 星数曲线

```mermaid
xychart-beta
    title "jamilerostami/Jamile_AI_RAG 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b799f75ce05a` · [字段定义](../../DATASET.md)*
