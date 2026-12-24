# tikoci/rosetta

⭐ 62 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tikoci/rosetta) · [官网](https://tikoci.github.io/p/rosetta) · 个人维护

**让 AI 助手可搜索 MikroTik RouterOS 文档的 MCP 服务器**

以 MCP 服务器形式向 AI 助手提供 MikroTik RouterOS 资料：约 400 页官方手册、CLI Reference 属性定义、70+ 版本（7.9 起）的命令树、changelog、约 150 台在售设备与约 250 台含 legacy 设备的硬件规格、约 3,000 条性能测试数据、约 750 条 YouTube 视频转录。检索层不用向量嵌入，而用 SQLite FTS5 全文检索（BM25 排序），无需 API key 或向量数据库，数据为单个 SQLite 文件。部署方式两种：RouterOS 7.22+ 的 /app 容器装在路由器上供网络内任意 AI 助手使用，或本地用 Bun 运行 stdio；另含无需 AI 的终端浏览器可直接查询数据库。文档仅覆盖 RouterOS v7。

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

- SQLite FTS5 全文检索替代向量嵌入，无需 API key
- 70+ 个 RouterOS 7 版本的命令树与 changelog 索引
- 可安装为 RouterOS /app 容器，网络内任意 MCP 客户端可用
- 内置终端 TUI 浏览器，无 AI 也可查询数据库

## 适用场景

- 配置 MikroTik 防火墙或网络时让 AI 助手查询官方文档
- 按版本查找 RouterOS 命令、参数与变更记录
- 查设备规格、价格与性能基准测试数据
- 在终端直接检索 RouterOS 文档而不调用 AI

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: MCP server that gives AI assistants searchable access to MikroTik RouterOS documentation, CLI Reference fields, vers
> L5: If you need MikroTik docs, you likely have a MikroTik. Install rosetta once as a container on your router using Rout
> L9: Instead of vector embeddings, rosetta uses **SQLite FTS5 full-text search** as the retrieval layer — SQL-as-RAG. For

## 星数曲线

```mermaid
xychart-beta
    title "tikoci/rosetta 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-24"]
    y-axis "stars" 56 --> 63
    line [57, 58, 59, 60, 61, 62, 62]
```

2026-11-25 57 → 2026-12-24 62（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cdf49c3fc0b3` · [字段定义](../../DATASET.md)*
