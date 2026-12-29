# happy-momo/neo4j-kg-mcp

⭐ 5 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/happy-momo/neo4j-kg-mcp) · 个人维护 · 中文 README

**面向 AI agent 的 Neo4j 知识图谱抽取 MCP 服务器**

一个 MCP 服务器，让 Claude Code、Cursor、WorkBuddy 等 MCP 客户端从 PDF、DOCX/DOC、XLSX/XLS、TXT 文档中抽取实体与关系并写入 Neo4j。服务器本身不含 LLM，也不需要 API key，抽取由宿主平台的模型完成；服务器负责文档解析分块、YAML 本体验证、参数化 Cypher 生成、三元组去重、实体消歧合并与幂等 MERGE 写入。支持 stdio 与 Streamable HTTP 两种传输，提供 16 个工具、4 个资源与 1 个 prompt 模板，任务进度持久化、可中断续跑，附零 LLM 依赖的评测脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 LLM 配置：抽取由宿主 agent 模型执行，服务器只做图写入层
- 10 个领域本体模板 + 自定义 YAML，validate_schema 支持对话式迭代修正
- 三层实体消歧：字符串归一化、相似度预检、agent 裁决，支持可选 embedding 通道
- MERGE 幂等写入与任务断点续跑，HTTP 模式支持 Bearer 鉴权与路径沙箱

## 适用场景

- 把一批 PDF/Word/Excel 文档批量抽取为 Neo4j 知识图谱
- 在 Dify/n8n 等平台中以 HTTP 方式接入图谱构建工具
- 先定义领域本体，再由 agent 对话式验证后进行受约束抽取

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **Neo4j Knowledge Graph MCP Server for AI Agents** — zero-LLM-config tool server that turns PDFs, Word, Excel and pl
> L5:  No internal LLM. No API keys. Your agent is the extraction engine.
> L22: performs entity-relationship extraction in a conversational chunk loop, while the server handles the

## 星数曲线

```mermaid
xychart-beta
    title "happy-momo/neo4j-kg-mcp 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `99425e1ee4da` · [字段定义](../../DATASET.md)*
