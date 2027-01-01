# VirtualFlyBrain/VFB3-MCP

⭐ 10 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/VirtualFlyBrain/VFB3-MCP) · [官网](https://vfb3-mcp.virtualflybrain.org) · 组织维护

**让 LLM 客户端查询果蝇神经解剖与连接组数据的 MCP 服务器**

Virtual Fly Brain 团队维护的 MCP 服务器，向 Claude、Copilot 及任意兼容 MCP 的客户端暴露查询果蝇（Drosophila melanogaster）神经解剖、连接组、基因表达与试剂数据的工具，包括词条检索、连接组连通性查询、多跳环路路径、神经递质预测、本体层级遍历与布尔集合运算等 14 个工具。提供官方托管服务（无需安装与 API key），也可本地通过 Node.js 源码或 Docker 运行；HTTP 模式无状态、可负载均衡。查询响应含缓存与计数状态标识，支持分页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个工具覆盖词条检索、连接组连通性、多跳路径与神经递质预测
- 托管服务无需安装、无需 API key，HTTP 模式无状态可负载均衡
- search_terms 与 virtualflybrain.org 网站使用同一 Solr 检索管线
- 支持 Docker Compose、手动构建与预构建镜像三种部署方式

## 适用场景

- 在 Claude Desktop 里用自然语言查询果蝇神经元的连接与环路
- 检索基因在特定脑区的表达模式与 GAL4 驱动系库存
- 跨 Hemibrain/FAFB 连接组数据集做连通性分析
- 将 VFB ID 与 FlyBase、CATMAID 等外部数据库标识互查

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server for Virtual Fly Brain (VFB): query *Drosophila melanogaster* neuroanatomy, con
> L14: This server provides tools to query VFB data, run queries, and search for terms. In HTTP mode it runs statelessly (
> L141: The MCP server exposes the following tools (available to assistants like Claude and Copilot):

## 星数曲线

```mermaid
xychart-beta
    title "VirtualFlyBrain/VFB3-MCP 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5f17d8547d96` · [字段定义](../../DATASET.md)*
