# Clod/harnessed-llmwiki

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**本地运行的 LLM 生成 Wiki 与 RAG 护栏试验台**

将 Karpathy 的 LLM Wiki 实现为本地应用：LLM 把用户文档转写为互相链接的 Markdown wiki 页，FastAPI + SQLite（FTS5、sqlite-vec）支持关键词、向量与混合检索，每句回答附引用并经护栏与验证检查。面向两类使用者：想在本地读 wiki 并提问的个人，以及构建前先在自己文档样本上试模型、护栏与 token 成本的 RAG 开发者。内置 agent 无需外部依赖，另提供可选 MCP server 供 Claude Desktop 等客户端查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄入与查询两阶段：LLM 写 wiki 页并建检索库，查询时混合检索后作答
- 输入/输出护栏与逐句验证，每条回答附审计页显示检索片段与流程路径
- 十六项 lint 检查发现矛盾、过期与无来源句子并自动修复安全项
- 模型切换仅是设置项，兼容任何 OpenAI 端点，附 token 计量与评测脚本

## 适用场景

- 把本地文档转成可提问、带引用的 wiki 知识库
- 在正式开发前用自家文档原型测试不同模型与护栏
- 通过 MCP 客户端（如 Claude Desktop）查询自己的 wiki
- 对比关键词、向量与混合检索在同一批文档上的效果

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L30: Harnessed LLM Wiki, called LLM Wiki in the rest of this page, is a wiki written by an LLM that runs inside a harnes
> L39: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-24", "2026-12-28"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-29 24 → 2026-12-28 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `82cec1ca0e06` · [字段定义](../../DATASET.md)*
