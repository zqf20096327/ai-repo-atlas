# AIAnytime/Awesome-MCP-Servers

⭐ 105 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器目录与 Python 参考实现教学仓库**

分两部分：一是 MCP（Model Context Protocol）服务器的社区分类目录，托管服务器每晚接受真实 MCP 握手检查，站点展示在线状态、需鉴权与否、工具数量及工具定义占用的上下文 token，提供复制即用的安装命令与 context budget 计算器；二是 Python 编写的可运行参考实现（weather、PubMed、Wikipedia、HTTP/SSE 模板等），可 clone 运行与复制。附付费 Spotlight 展示位。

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

- 每晚对每个托管服务器执行真实 MCP 握手的可用性检查与 uptime 历史
- 展示各服务器工具名称、描述、输入 schema 及上下文 token 开销，含 context budget 计算器
- 7 个可本地运行的 Python 参考实现（stdio/SSE/Streamlit host）
- community 目录按类别组织，区分 stdio/http/sse 部署方式

## 适用场景

- 为 MCP 客户端挑选当前可用、工具开销可控的服务器
- clone weather 等示例学习如何编写自己的 MCP 服务器
- 查找无账号零配置即可接入的 MCP 服务器

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L21: The Model Context Protocol is the open standard for connecting AI
> L24: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L25: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 86 --> 106
    line [87, 88, 90, 91, 92, 94, 97, 98, 100, 102, 103, 104, 105]
```

2026-11-24 87 → 2026-12-23 105（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `9881e092064e` · [字段定义](../../DATASET.md)*
