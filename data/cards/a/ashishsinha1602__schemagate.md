# ashishsinha1602/schemagate

⭐ 129 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**Text-to-SQL 的 schema 访问控制库：按调用者权限裁剪提示词**

面向构建 SQL agent 的开发者的 Python 库与 MCP 服务器：在选择 schema 阶段先按调用者身份和授权过滤表清单，无权限的表不会进入提示词，从源头避免 RLS 静默过滤导致的"查无数据"误导，同时削减 schema token（官方称 50+ 表库中位节省 91.1%）。选择器本身用 BM25 加哈希嵌入器离线运行，不调用模型；支持 LangChain、LlamaIndex、MCP 等接入，提供 CLI demo、浏览器页面与 uvx 一键 MCP 服务器。唯一硬依赖为 SQLAlchemy，提供付费托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者 Principal/Role 过滤 schema，无权限表完全不出现在提示词中
- 选择器不调用模型：BM25+哈希嵌入器离线毫秒级运行
- 支持 Postgres、Oracle、MySQL、SQL Server、SQLite，提供 MCP 服务器与托管版
- BIRD Mini-Dev 等多个基准上有官方记录的评测结果

## 适用场景

- 给企业 SQL agent 加一层按角色的表级访问控制
- 大库上削减 text-to-SQL 的 prompt token 成本
- 通过 MCP 让 Claude Code/Copilot 只见到调用者可读的表

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L207: That's the whole thing. One dependency (SQLAlchemy), no API key, no model
> L235: For Claude, VS Code / Copilot, Cursor, LangGraph or any MCP client. `schemagate-mcp` brings every database

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 125 --> 156
    line [154, 140, 135, 136, 137, 128, 127, 128, 129, 129]
```

2026-11-07 154 → 2026-12-07 129（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `d101caee7a0c` · [字段定义](../../DATASET.md)*
