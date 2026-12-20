# ProfessionalWiki/MediaWiki-MCP-Server

⭐ 157 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) · [官网](https://professional.wiki/en/mediawiki-mcp-server) · 组织维护

**连接 LLM 客户端与任意 MediaWiki 的 MCP 服务器**

实现 Model Context Protocol 的服务器，让 LLM 客户端调用工具读写任意 MediaWiki 站点。提供页面读取（比对、搜索、历史、文件获取）、页面写入（创建/编辑/删除/上传，经 OAuth 授权）、wiki 管理与 OAuth 工具，并按 wiki 安装的扩展（NeoWiki、Semantic MediaWiki、Bucket、Cargo、Wikibase）注册对应查询/编辑工具。支持 stdio 与 http 传输、多 wiki 配置、只读控制与环境变量调整内容字节上限。以 npm 包分发，MIT 许可。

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

- 40+ MCP 工具：页面读写、文件上传、最近更改、站点信息等
- 按扩展注册的扩展包工具（Wikibase、Cargo、Semantic MediaWiki 等）
- 支持 stdio/http 传输、多 wiki 配置与 OAuth 认证
- 响应同时提供 prose content 与 structuredContent JSON

## 适用场景

- 让 Claude Code、Cursor 等 MCP 客户端查询和编辑公司内部 wiki
- 通过 LLM 对话批量搜索与比对 wiki 页面修订
- 在接入 Wikibase/NeoWiki 知识图谱的 wiki 上执行 SPARQL/Cypher 查询

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L4: An MCP (Model Context Protocol) server that enables Large Language Model (LLM) clients to interact with any MediaWik
> L10: Every tool that operates on a wiki accepts an optional `wiki` argument naming the wiki to act on (the wiki-manageme

## 星数曲线

```mermaid
xychart-beta
    title "ProfessionalWiki/MediaWiki-MCP-Server 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 147 --> 158
    line [148, 150, 152, 153, 154, 155, 156, 157, 156, 157, 156, 157, 157]
```

2026-11-21 148 → 2026-12-20 157（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `28ca76fde572` · [字段定义](../../DATASET.md)*
