# StanislavV01/pdfctx

⭐ 211 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/StanislavV01/pdfctx) · [官网](https://stanislavv01.github.io/pdfctx/) · 个人维护

**为 AI agent 提供本地文档检索的 MCP 服务器**

pdfctx 将 PDF、Word、PowerPoint、HTML、Markdown 文档解析为带页码与边框坐标的章节树（段落+表格），并向 MCP 客户端（Claude、Cursor 等）提供导航、搜索、引用与上下文打包工具。索引阶段不调用 LLM；支持 SEC 风格无边框表格的逐行读取；每次搜索约 50ms、无 API key；本地运行并提供 FastAPI Web 演示与 FinanceBench 基准脚本。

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

- 本地 MCP 服务器：提供导航、搜索、引用与 context pack 工具
- 无 LLM 索引：文档解析为带页码与 bounding box 的章节树
- 逐行读取无边框 SEC 风格表格，记录每次读取日志
- FinanceBench 检索与 agent 基准结果随仓库附带

## 适用场景

- 让 Claude/Cursor 等 agent 检索与引用 SEC 财报文档
- 本地环境对 PDF 文档库做快速页级检索
- 为 agent 生成带出处的上下文包以控制 token 消耗

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: pdfctx turns documents into a section tree of paragraphs and tables with page + bounding box on every block, and
> L6: gives agents (Claude, Cursor, any MCP client) tools to navigate, search, cite and pack context. It reads
> L12: Local-first

## 星数曲线

```mermaid
xychart-beta
    title "StanislavV01/pdfctx 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 200 --> 212
    line [201, 211]
```

2026-12-14 201 → 2026-12-16 211（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `0993e4fbba8d` · [字段定义](../../DATASET.md)*
