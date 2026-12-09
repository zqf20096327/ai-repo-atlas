# nexoral/AxioDB

⭐ 35 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/nexoral/AxioDB) · [官网](https://axiodb.in) · 个人维护

**面向 AI Agent 的嵌入式文档数据库，内嵌即可用**

纯 TypeScript 编写的嵌入式数据库，以 npm 包形式在应用内运行，无需独立数据库进程；提供 ACID 事务、WAL 崩溃恢复、内存缓存读取、查询操作符与 $lookup 聚合，以及内置的精确 k-NN 向量搜索（Cosine/Dot/Euclidean）。可开启 HTTP REST（27018 端口）、TCP（27019）与 MCP 服务器（27020，46 个工具）三种远程接口。需 Node.js ≥22，宣称适用 1,000–500,000 文档规模，并明确列出不适用的场景（海量记录、高并发、分布式集群）。附 Electron 桌面 GUI、Go CLI 与 Docker 镜像。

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

- 内嵌运行，零原生依赖，无需 node-gyp 编译
- ACID 事务与 Write-Ahead Logging 崩溃恢复
- 内置精确 k-NN 向量搜索与混合查询过滤
- 内置 MCP 服务器（46 个工具）供 AI Agent 管理数据库

## 适用场景

- 为 AI Agent 存储对话历史、工具调用与状态
- Agent 情景记忆的向量相似度检索与 RAG
- 桌面/Electron 应用内嵌数据存储
- 不搭数据库服务器的快速原型开发

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Embedded Database for AI Agents
> L92: * 🚀 **Zero-Setup Embedded Database** — Runs directly inside your application with `new AxioDB()`. No background dat
> L97: * 🤖 **Built-in AI Agent MCP Server** — Pass `{ MCP: true }` to instantly boot an official Model Context Protocol se

## 星数曲线

```mermaid
xychart-beta
    title "nexoral/AxioDB 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `478b97ff99b4` · [字段定义](../../DATASET.md)*
