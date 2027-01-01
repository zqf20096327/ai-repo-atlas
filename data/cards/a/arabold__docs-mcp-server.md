# arabold/docs-mcp-server

⭐ 2,024 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/arabold/docs-mcp-server) · [官网](https://grounded.tools) · 个人维护

**为 AI 编码助手提供按版本索引的文档检索 MCP 服务器**

一个 MCP 服务器：从网站、GitHub/Gitea/Forgejo 仓库、npm、PyPI 与本地文件夹抓取文档，按库版本分别建立索引，通过 MCP（stdio 或 Streamable HTTP）、命令行与 Web UI 提供检索；全文检索为主，可配置嵌入模型启用向量检索，索引用本地 SQLite 存储。需 Node.js 22.14+ 或 Docker 运行。遥测默认开启，可关闭。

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

- 支持网站、代码托管仓库、npm/PyPI 包与本地文件夹/压缩包作为文档来源
- 每个库版本独立索引，检索指向项目实际使用的版本
- 抓取时识别 llms.txt 并优先读取站点发布的 Markdown 版本
- 提供 CLI、Web UI 与 Helm/Kubernetes 部署方式

## 适用场景

- 让编码助手按我项目的依赖版本查阅库文档
- 为多个库的官方文档建立本地可检索索引
- 在脚本或编码代理中用 CLI 索引和搜索文档

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Grounded Docs gives your AI coding assistant a documentation index that matches the library versions you use. It fet
> L16: - Works with any MCP client, over stdio or Streamable HTTP.
> L5: It is an open-source alternative to Context7, Nia and Ref.Tools.

## 星数曲线

```mermaid
xychart-beta
    title "arabold/docs-mcp-server 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1922 --> 2033
    line [1931, 1934, 1938, 1942, 1946, 1949, 1955, 1959, 1962, 1968, 1970, 1978, 1979, 1981, 1985, 1989, 1994, 1998, 2001, 2005, 2012, 2019, 2020, 2024]
```

2026-12-03 1,931 → 2027-01-01 2,024（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `0b6d67122b84` · [字段定义](../../DATASET.md)*
