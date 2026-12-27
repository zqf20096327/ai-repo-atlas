# tikoci/rosetta

⭐ 62 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tikoci/rosetta) · [官网](https://tikoci.github.io/p/rosetta) · 个人维护

**为 AI 助手提供 MikroTik RouterOS 文档检索的 MCP 服务器**

以 MCP 服务器形式提供 RouterOS 文档（约 400 页）、CLI Reference 属性定义、70+ 版本的命令树、变更日志、约 150 台在售设备与约 250 台含 EOL 设备的硬件资料、约 3,000 条性能测试数据及约 750 条 YouTube 视频转录。检索层不使用向量嵌入，而以 SQLite FTS5 全文检索加 BM25 排序实现（SQL-as-RAG），无需 API key。可部署为路由器 /app 容器供网络上任意 MCP 客户端访问，或经 Bun 在本地以 stdio 运行；亦内置无需 AI 的终端浏览界面。文档仅覆盖 RouterOS v7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 + BM25 检索层，无需向量库与 API key
- 数据源覆盖文档、命令树（约 5,000 命令）、70+ 版本历史、硬件规格与基准测试
- 支持部署在 RouterOS 7.22+ /app 容器，网络内任意 MCP 客户端可用
- 内置无需 AI 的终端卡片目录浏览界面

## 适用场景

- 让 Claude/Copilot/Cursor 等 MCP 客户端查询 RouterOS 命令与文档
- 在路由器上部署一次，全网 AI 助手共享访问
- 按版本查阅 RouterOS 7 命令树与变更日志
- 不依赖 AI 直接在终端检索 MikroTik 资料

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: MCP server that gives AI assistants searchable access to MikroTik RouterOS documentation, CLI Reference fields, vers
> L5: If you need MikroTik docs, you likely have a MikroTik. Install rosetta once as a container on your router using Rout
> L9: Instead of vector embeddings, rosetta uses **SQLite FTS5 full-text search** as the retrieval layer — SQL-as-RAG. For

## 星数曲线

```mermaid
xychart-beta
    title "tikoci/rosetta 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-27"]
    y-axis "stars" 56 --> 63
    line [57, 58, 59, 60, 61, 62, 62]
```

2026-11-28 57 → 2026-12-27 62（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0a01657da0fe` · [字段定义](../../DATASET.md)*
