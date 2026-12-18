# ProfessionalWiki/MediaWiki-MCP-Server

⭐ 156 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) · [官网](https://professional.wiki/en/mediawiki-mcp-server) · 组织维护

**MCP 服务器：让 LLM 客户端读写任意 MediaWiki**

实现 Model Context Protocol 的服务器，使支持 MCP 的 LLM 客户端与 MediaWiki wiki 交互：提供页面读取（获取、搜索、比较、历史、最近更改等 13 个工具）、页面写入（创建、编辑、移动、删除、文件上传等 10 个需授权工具）、wiki 管理与 OAuth 工具，并按 wiki 已装扩展注册 NeoWiki、Semantic MediaWiki、Cargo、Wikibase 等扩展包工具。支持多 wiki 配置、stdio/http 传输、环境变量调节内容字节上限。通过 NPM 分发，MIT 许可，非公开 wiki 或需认证工具时需 config.json 配置。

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

- 20+ 个 MCP 工具覆盖页面读取、写入、wiki 管理与 OAuth
- 多 wiki 配置，工具可按 wiki key 定向调用
- 按扩展注册的扩展包工具：NeoWiki、Semantic MediaWiki、Cargo、Wikibase 等
- 支持 stdio 与 http 传输及响应字节上限等环境变量配置

## 适用场景

- 让 Claude Code、Cursor 等 MCP 客户端查询和编辑公司内部 wiki
- 通过 AI 客户端批量搜索、比较、更新 MediaWiki 页面
- 对 Wikibase/Semantic MediaWiki 数据执行 SPARQL 或 #ask 查询
- 将私有 wiki 接入带 OAuth 认证的 AI 工作流

## 场景标签

 · 领域:LLM 基础设施/MCP 服务器

## 证据(README 行号)

> L4: An MCP (Model Context Protocol) server that enables Large Language Model (LLM) clients to interact with any MediaWik
> L149: |`MCP_TRANSPORT`|Type of MCP server transport (`stdio` or `http`)|`stdio`|
> L176: ## Authentication

## 星数曲线

```mermaid
xychart-beta
    title "ProfessionalWiki/MediaWiki-MCP-Server 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 147 --> 158
    line [148, 150, 152, 153, 154, 155, 156, 157, 156, 157, 156]
```

2026-11-19 148 → 2026-12-18 156（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `015d0b153556` · [字段定义](../../DATASET.md)*
