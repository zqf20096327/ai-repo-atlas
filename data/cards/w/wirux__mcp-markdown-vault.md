# wirux/mcp-markdown-vault

⭐ 12 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wirux/mcp-markdown-vault) · [官网](https://www.npmjs.com/package/@wirux/mcp-markdown-vault) · 个人维护

**面向 AI agent 的 Markdown 笔记库 MCP 服务器：语义检索与精准编辑**

一个 MCP 服务器，让 Claude Desktop、Claude Code 等 MCP 客户端直接读写 Obsidian/Logseq/Dendron/Foam 等任意 Markdown 文件夹，无需运行笔记应用或安装插件。提供笔记 CRUD、基于 remark AST 的局部编辑（标题/块级定位，带 dry-run diff 预览与 Levenshtein 模糊匹配）、混合语义检索（本地 all-MiniLM-L6-v2 嵌入 + TF-IDF + 邻近度）、回链索引、模板创建与 Petri 网工作流状态机。支持 stdio 与 SSE 双传输，需 Node.js >= 22，提供 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置本地嵌入的混合语义搜索，零配置、无需 API key（Ollama 可选）
- AST 精准编辑：按标题/块 ID 打补丁，支持 dry-run diff 与批量编辑
- stdio 与 SSE 双传输，多客户端 HTTP 模式带 Bearer 认证
- 可选接入 Ollama（nomic-embed-text）与 Qdrant 向量库

## 适用场景

- 让 Claude Desktop 直接检索和编辑我的 Obsidian/Logseq 笔记库
- 不用启动笔记应用，AI 直接读写 Markdown 文件夹
- 在 Docker 里多客户端共享一个笔记库的语义检索服务

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L15: mcp-markdown-vault MCP server
> L25: |🚫|**No app or plugins required**|Most Obsidian MCP servers (mcp-obsidian, obsidian-mcp-server) need Obsidian runni
> L46: |🌐|**Dual transport**|Stdio (single client) or HTTP (multi-client: SSE streams plus stateless Streamable HTTP, Dock

## 星数曲线

```mermaid
xychart-beta
    title "wirux/mcp-markdown-vault 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-03 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4c9bb38b5550` · [字段定义](../../DATASET.md)*
