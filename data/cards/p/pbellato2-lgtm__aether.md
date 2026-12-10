# pbellato2-lgtm/aether

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/pbellato2-lgtm/aether)

**AI agent 的通用记忆层：可检索 workspace + MCP 接入**

开源、可自托管的 agent 共享记忆基础设施：将记忆、项目、关系与上下文集中在一个版本化、可搜索的 workspace 中，任何兼容 MCP 的 agent 均可查询。提供 API REST、TypeScript SDK 与 MCP 服务器（HTTP 与 STDIO 传输），混合检索结合文本与 embeddings（需配置 provider），并以 Three.js 渲染的 Knowledge Space 3D 场景浏览数据。要求 Node.js 22+，开发用 PGlite，生产用 PostgreSQL + pgvector。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 原生接入：Claude Code、OpenCode、Cursor 等兼容客户端可用
- 混合检索：文本搜索与 embeddings 结合（配置 provider 后）
- 40 种 provider 目录，loopback 本地连接无需 API key，密钥静态加密
- 自托管：开发 PGlite，生产 PostgreSQL + pgvector，无 SaaS 依赖

## 适用场景

- 为多个 agent 提供共享、版本化的长期记忆库
- 通过 MCP 让 Claude Code/Cursor 等客户端读写记忆
- 自托管部署带认证与 TLS 的网络实例
- 用 3D 视图浏览项目与记忆的关系结构

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: O Aether é uma infraestrutura open source de memória compartilhada para agentes de IA. Em vez de espalhar contexto 
> L71: - **MCP nativo:** ferramentas e recursos para Claude Code, OpenCode, Cursor e clientes compatíveis.
> L82: - **MCP:** SDK oficial `@modelcontextprotocol/sdk`

## 星数曲线

```mermaid
xychart-beta
    title "pbellato2-lgtm/aether 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf8e0ad24d9c` · [字段定义](../../DATASET.md)*
