# Clod/harnessed-llmwiki

⭐ 27 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**本地运行的 LLM Wiki 与 RAG 测试台：护栏与验证齐备**

将 Karpathy 的 LLM Wiki 想法实现为本地应用：LLM 把文档转写为互链的 Markdown wiki，并提供聊天问答。检索支持关键词、向量与混合三种方式，每句回答附引用编号，代码层护栏在 LLM 前后检查输入与输出（黑名单、无引用句子标记、数字校验）。内嵌 agent、16 项 lint 自检、git 式历史、审计页与 token 记账，兼作 RAG 原型工作台，可外接 MCP 客户端查询。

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

- 每句回答附引用编号，Verify 框标记无来源支撑的句子
- 输入/输出护栏以 pydantic-graph 工作流实现，可自然语言请求新增规则
- 支持 Ollama/LM Studio 本地模型与任意 OpenAI 兼容端点，切换模型不需重启
- 向量搜索默认关闭；SQLite FTS5 + sqlite-vec 混合检索

## 适用场景

- 把本地文档转成可问答、带引用的 wiki 知识库
- 在自建 RAG 系统前用样例文档试验模型、护栏与 token 成本
- 通过 Claude Desktop 等 MCP 客户端查询 wiki
- 对比关键词/向量/混合检索的命中差异

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L30: Harnessed LLM Wiki, called LLM Wiki in the rest of this page, is a wiki written by an LLM that runs inside a harnes
> L35: - **Query** searches that database by keywords, by vectors or with both searches (hybrid), and the LLM answers from
> L39: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-24", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-04 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `54ca9f1777e9` · [字段定义](../../DATASET.md)*
