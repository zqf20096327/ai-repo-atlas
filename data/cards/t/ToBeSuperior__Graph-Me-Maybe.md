# ToBeSuperior/Graph-Me-Maybe

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/ToBeSuperior/Graph-Me-Maybe) · [官网](https://graphme.io) · 个人维护

**把文档和邮件建成知识图谱的桌面 RAG 应用**

开源桌面应用，将 PDF、Word、PowerPoint、Excel、HWP 及邮件按渲染页面读取，由视觉-语言模型解析版面结构，构建 Neo4j 知识图谱并回答问题，每条回答标注到具体页面、单元格或幻灯片并高亮；采用向量+全文混合检索与文档间互引链接。图谱与搜索本地运行，仅页面读取与问答发送到用户选择的服务商；提供 CLI、Python、HTTP API 及 MCP 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答引用精确页面/单元格/幻灯片并在渲染页面上高亮
- 本地 Neo4j 图谱与本地搜索模型，无需 Docker 与账户
- 通过 Thunderbird 读取邮件，附件作为文档读取
- 提供 CLI、Python、HTTP API 与 MCP（Claude Code/Cursor）接口

## 适用场景

- 对企业规范、测试记录等文档提问并核对原文出处
- 把邮箱里的往来邮件与附件纳入同一知识图谱检索
- 让 Claude Code、Cursor 等工具通过 MCP 搜索和读取本地文档
- 导出 Neo4j 图谱到 Desktop 或 Aura 复用 GraphRAG 检索

## 场景标签

`RAG` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L27: Graph-Me-Maybe is a desktop app that reads your documents the way a person does — as rendered
> L71: - **Local graph and local search.** The app installs and runs its own Neo4j (no Docker, no account)
> L74: - **An API key, or a subscription you already have.** Pages are read and answers written by OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "ToBeSuperior/Graph-Me-Maybe 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 21
    line [12, 13, 14, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-04 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5dd71842d6f5` · [字段定义](../../DATASET.md)*
