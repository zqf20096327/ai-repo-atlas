# nexoral/AxioDB

⭐ 35 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/nexoral/AxioDB) · [官网](https://axiodb.in) · 个人维护

**面向 AI Agent 的嵌入式数据库：应用内直接运行，无需部署数据库服务**

纯 TypeScript 编写的嵌入式文档数据库，通过 `new AxioDB()` 在应用进程内运行，无需后台服务、Docker 或原生编译。核心功能包括 ACID 事务与 WAL 崩溃恢复、内存缓存、条件/聚合查询，以及内置的精确 k-NN 向量搜索（Cosine/Dot/Euclidean，Worker Thread 加速）。AI 相关机制：可开关的 MCP 服务器（端口 27020，46 个工具供 Claude、Cursor 等 agent 管理数据库状态）、官方 agent skill（npx skills add 生成经验证的查询语法）、内置 HTTP/TCP 服务器。文档标注适用规模为 1,000–500,000 条文档，大规模或高并发场景文档建议改用 PostgreSQL/MongoDB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零原生依赖的嵌入式文档数据库，支持 Node.js（≥22）/Bun/Deno
- 内置精确 k-NN 向量搜索与混合查询+向量过滤，在嵌入/HTTP/TCP/MCP 四种入口可用
- MCP 服务器开关开启后提供 46 个工具供 AI agent 管理数据库
- ACID 事务与 Write-Ahead Logging，进程崩溃或断电时自动回滚

## 适用场景

- 为 agent 保存会话历史、工具调用记录与状态的本地记忆存储
- 做 agent 情景记忆的向量检索（RAG）
- 桌面/Electron 应用中内嵌数据库，避免用户机器更新时损坏数据
- 不搭 Docker 或云数据库的原型快速开发

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L4:  Everything you expect from a production database without having to run a database.
> L76: * **AI Semantic Search & RAG** — Perform exact k-NN vector similarity search for agent episodic memory and retrieva
> L100: * 🤖 **Built-in AI Agent MCP Server** — Pass `{ MCP: true }` to instantly boot an official Model Context Protocol s

## 星数曲线

```mermaid
xychart-beta
    title "nexoral/AxioDB 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-12-04 35 → 2027-01-02 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aed873e675ad` · [字段定义](../../DATASET.md)*
