# HiAi-gg/docsmint

⭐ 74 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/HiAi-gg/docsmint) · [官网](https://docsmint.com) · 组织维护

**自托管知识库：供 AI agent 读写并与人共用**

自托管的知识库与 wiki，提供富文本编辑器与 Markdown 视图、版本历史、导入导出（Markdown/JSON/DOCX/PDF）、带密码与有效期的链接分享。搜索合并关键词、容错匹配与语义检索，文档保存后后台索引，检索前后应用访问权限。内置 MCP server，为每个客户端提供 24 个工具、2 个 prompt 和 3 个资源，按类别 key 分级授权 read/edit/write。附 TypeScript SDK、CLI 与 REST API。基础编辑与关键词搜索无需 AI 提供商即可运行，语义搜索与文档图谱需 OpenRouter、Ollama 或 OpenAI 兼容提供商。Docker Compose 一键部署，数据存于自有 PostgreSQL 与 S3 兼容存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server：24 个工具供 Claude/ChatGPT/Gemini 等客户端读写文档
- 混合搜索：关键词、容错匹配与语义检索合并，加 reranker 可选
- 类别 API key 分别授予 read/edit/write 权限
- 数据留在自有 PostgreSQL（pgvector + Apache AGE）与 S3 兼容存储

## 适用场景

- 让 Claude Code 等编码 agent 检索 runbook 并更新发布清单
- 团队知识库，人和 AI agent 共同维护文档
- 本地部署并让语义检索数据不出服务器（Ollama 路径）
- 用 SDK/CLI 从代码或终端查询与写入文档

## 场景标签

`知识库管理` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3:  The self-hosted knowledge base your AI agents can read and edit.
> L227: **Do I need an AI provider?** The editor, folders, sharing, and keyword search work
> L82: Every client gets the same 24 tools to search, read, write, and organize documents,

## 星数曲线

```mermaid
xychart-beta
    title "HiAi-gg/docsmint 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-20", "2026-12-23", "2027-01-02"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-12-03 72 → 2027-01-02 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `dda6916ea124` · [字段定义](../../DATASET.md)*
