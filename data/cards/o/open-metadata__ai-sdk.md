# open-metadata/ai-sdk

⭐ 17 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/open-metadata/ai-sdk) · 组织维护

**为数据团队提供通过 MCP 工具与 Collate AI 助手访问元数据的 SDK**

OpenMetadata 与 Collate 的 AI SDK，提供两条路径：将元数据平台暴露为 MCP 工具（语义搜索、血缘遍历、词汇表与 PII 分类读写、元数据变更），供任意 LLM 构建 AI 应用；以及调用 Collate AI Studio 预构建的智能体（支持流式、多轮对话、异步）。提供 Python/TypeScript/Java/CLI/n8n 五种形态，TypeScript 零运行时依赖，兼容 Node.js 18+、浏览器、Deno、Bun。附带 Context Memories 混合检索与 AI Chat 评测（CSV/JSON 用例、exact/LLM 评分、报告对比）。需连接 OpenMetadata/Collate 2.1 服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具：语义搜索、血缘遍历、词汇表/PII 分类读写、元数据变更
- Python/TypeScript/Java/CLI/n8n 五种 SDK 形态，TypeScript 零运行时依赖
- Context Memories 知识存储与向量+关键词混合检索
- evals 工作流：CSV/JSON 定义用例，exact 或 LLM 评分并对比运行结果

## 适用场景

- 让 LLM agent 通过 MCP 工具查询和管理数据平台元数据
- 用 CLI 评测 Collate AI Chat 对业务问题的回答质量
- 在 CI 中运行 schema 变更的影响分析
- 通过 n8n 自动分析数据质量故障并推送 Slack

## 场景标签

`Agent 框架` `模型评测` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L3: Bring AI to your metadata. The OpenMetadata AI SDK gives you programmatic access OpenMetadata and Collate through tw
> L17: OpenMetadata exposes an MCP server at `/mcp` that turns your data management platform into a set of tools any LLM c
> L34: With Collate, you get access to **AI Studio** — a platform for creating and managing AI agents that are purpose-bui

## 星数曲线

```mermaid
xychart-beta
    title "open-metadata/ai-sdk 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c186786559d0` · [字段定义](../../DATASET.md)*
