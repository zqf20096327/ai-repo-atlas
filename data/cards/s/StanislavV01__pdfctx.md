# StanislavV01/pdfctx

⭐ 1,204 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/StanislavV01/pdfctx) · [官网](https://stanislavv01.github.io/pdfctx/) · 个人维护

**供 AI agent 检索 PDF/Word/PPT 文档的本地 MCP 服务器**

pdfctx 将 PDF、Word、PowerPoint、HTML 与 Markdown 文档解析为带页码和边界框的段落与表格区块树，构建分节结构索引，索引阶段不调用任何模型。它以本地 MCP 服务器形式提供导航、搜索、引用与上下文打包工具，供 Claude、Cursor 等 MCP 客户端调用；读取 SEC 式无边框表格并记录每次读取。README 附带 FinanceBench 检索与 agent 基准、FastAPI Web 演示及基准脚本，检索延迟约 50 ms，搜索无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 索引阶段不使用 LLM，索引 84 份财报约 5 分钟
- 每个区块带页码与边界框，可定位引用原文位置
- 本地 MCP 服务器，提供 navigate/search/cite/context_pack 工具
- 每次搜索可通过 Trace 或 PDFCTX_LOG=debug 输出路由决策日志

## 适用场景

- 让 agent 检索并引用 SEC 财报等长文档中的证据页
- 在本地 MCP 客户端中接入文档搜索工具
- 对文档检索系统做可复现的基准评测与差异分析

## 场景标签

`文档解析` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: pdfctx turns documents into a section tree of paragraphs and tables with page + bounding box on every block, and
> L6: gives agents (Claude, Cursor, any MCP client) tools to navigate, search, cite and pack context. It reads
> L15: pdfctx MCP server

## 星数曲线

```mermaid
xychart-beta
    title "StanislavV01/pdfctx 星数(近 17 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 99 --> 1327
    line [201, 211, 530, 729, 730, 858, 967, 1051, 1104, 1185, 1225, 1224, 1220, 1212, 1210, 1206, 1206]
```

2026-12-14 201 → 2027-01-02 1,206（+1,005）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e25cce6cc1f4` · [字段定义](../../DATASET.md)*
