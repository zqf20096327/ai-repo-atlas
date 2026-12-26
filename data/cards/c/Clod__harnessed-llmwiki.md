# Clod/harnessed-llmwiki

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**把文档转成本地可问答 wiki 的 RAG 应用与测试台**

将文档摄入为互链的 Markdown wiki 页面，并可在聊天中以引用回答问题；同时作为 RAG 测试台，可在自有文档样本上试验模型、检索方式与护栏。内置输入/输出护栏（黑名单拒绝、无依据句子/数字标记）、每回答审计页与 token 统计，聊天/摄入/视觉模型均可指向任意 OpenAI 兼容端点且无需重启切换。运行于本机 localhost、无鉴权，面向单机单用户；PDF 与 office 文件摄入需 Java 运行时（office 另需 LibreOffice）。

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

- LLM 自动把文档生成互链 wiki 并随新增文档更新
- 输入/输出护栏：黑名单拒绝、无来源句子与数字标红、支持概率阈值标记
- 内置 16 项 lint 自维护检查与自动修复，wiki 每次变更即 git 提交
- 任意 OpenAI 兼容端点可配置，含关键词/向量/混合三种检索对比

## 适用场景

- 把自有文档变成带引用、可问答的本地知识库
- 构建 RAG 系统前在样本文档上试选模型与护栏
- 通过 MCP 客户端（如 Claude Desktop）查询 wiki 内容

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **Karpathy's LLM Wiki as a local application, and a test bench for RAG systems with guardrails and verification.**
> L30: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag
> L39: You give the application your documents. The LLM reads each document and writes a wiki. The wiki is a set of interl

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-24", "2026-12-26"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-29 24 → 2026-12-26 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `68854458c5f3` · [字段定义](../../DATASET.md)*
