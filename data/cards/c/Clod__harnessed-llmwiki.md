# Clod/harnessed-llmwiki

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**把文档转成本地可问答的 wiki，兼作 RAG 测试台**

本地运行的 Web 应用（FastAPI + SQLite，含 FTS5 与 sqlite-vec）：LLM 将用户文档改写为互链的 Markdown wiki，逐句带引用，并在新增文档时更新；内置 agent、16 项 lint 检查、git 提交式历史与关系图。同时作为 RAG 系统测试台：可在自有文档上试用不同模型、输入/输出 guardrail、句子与数字验证、token 统计与 LLM-as-judge 评估。模型通过任意 OpenAI 兼容端点配置；单机单用户，服务无认证。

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

- 文档→互链 Markdown wiki，逐句引用来源并随文档增量更新
- 输入/输出 guardrail、句子验证、答案审计页与 token 统计
- 支持关键词/向量/混合三种检索对比，向量检索默认关闭
- 可选 MCP server 供 Claude Desktop 等 MCP 客户端查询 wiki

## 适用场景

- 把本地文档整理成带引用、可问答的 wiki
- 正式开发 RAG 前在自选文档上试不同模型与 guardrail
- 比较模型在引用、拒答与检索工具调用上的表现
- 让 Claude Desktop 等 MCP 客户端查询自己的 wiki

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L28: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag
> L37: You give the application your documents. The LLM reads each document and writes a wiki. The wiki is a set of interl
> L67: |**Model evaluation**|**Switching models is a setting, not a code change.** The Settings tab sets the chat, ingesti

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-21"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-29 24 → 2026-12-21 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `69865e35f59e` · [字段定义](../../DATASET.md)*
