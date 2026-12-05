# ProfessionalWiki/MediaWiki-MCP-Server

⭐ 155 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ProfessionalWiki/MediaWiki-MCP-Server) · [官网](https://professional.wiki/en/mediawiki-mcp-server) · 组织维护

**让 LLM 客户端读写任意 MediaWiki 的 MCP 服务器**

实现 Model Context Protocol 的服务器，使 LLM 客户端可对任意 MediaWiki 站点执行读取与写入操作：页面读取（检索、对比差异、历史版本、文件获取等 18 个工具）、页面写入（创建/删除/移动/保护/上传，需 OAuth 认证并按权限控制）、多 wiki 管理与 OAuth 令牌管理；并按站点安装的扩展（NeoWiki、Semantic MediaWiki、Cargo、Wikibase 等）动态注册扩展包工具。通过 stdio 或 http 传输运行，NPM 分发，MIT 许可，支持环境变量与 config.json 配置。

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

- 18 个页面读取工具与 10 个认证后写入工具（创建/删除/移动/上传等）
- 多 wiki 配置，每个工具可用 wiki 参数指向目标站点
- 按站点扩展动态注册工具包（NeoWiki、Semantic MediaWiki、Cargo、Wikibase、Bucket）
- 支持 stdio/http 传输、OAuth 认证与只读站点保护

## 适用场景

- 让 Claude Code、Cursor 等客户端查询和编辑公司内部 MediaWiki 知识库
- 通过 AI 客户端批量检索维基页面、对比版本差异
- 对装有 Wikibase/Semantic MediaWiki 的站点执行结构化查询

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4: An MCP (Model Context Protocol) server that enables Large Language Model (LLM) clients to interact with any MediaWik
> L149: |`MCP_TRANSPORT`|Type of MCP server transport (`stdio` or `http`)|`stdio`|

## 星数曲线

```mermaid
xychart-beta
    title "ProfessionalWiki/MediaWiki-MCP-Server 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 139 --> 156
    line [144, 140, 147, 148, 150, 152, 153, 154, 155, 155]
```

2026-11-02 144 → 2026-12-05 155（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cf4141595782` · [字段定义](../../DATASET.md)*
