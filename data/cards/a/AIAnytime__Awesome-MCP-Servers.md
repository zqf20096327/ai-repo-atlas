# AIAnytime/Awesome-MCP-Servers

⭐ 100 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**面向 MCP 使用者的服务器目录：每晚实测可用性并附 Python 示例**

该仓库包含两部分：一是按类别组织的 MCP 服务器社区目录，托管在 mcp.aianytime.net，每晚对每个托管服务器发送真实 MCP 握手检测，展示在线状态、是否需要鉴权、工具数量及工具定义占用的上下文 token，并提供上下文预算计算器与免账号零配置服务器清单；二是 Python 编写的参考实现教学仓库（weather、pubmed、wiki、SSE 模板等 7 个），可本地克隆运行。MIT 许可，由 AI Anytime 维护，社区贡献条目，设有付费 Spotlight 展位（不影响检测与排序）。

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

- 每晚对每个托管服务器执行真实 MCP 握手检测，附在线历史与状态分类
- 展示每个服务器的工具名称、描述、输入 schema 及上下文 token 成本
- 提供上下文预算计算器与免账号零配置服务器列表
- 含 7 个可本地运行的 Python 参考实现与 SSE 远程服务器模板

## 适用场景

- 为 AI 助手挑选 MCP 服务器前先查看其在线状态与工具清单
- 评估一套 MCP 配置会占用多少 prompt 上下文
- 克隆 weather 等示例学习如何编写 MCP 服务器
- 在 MCP 客户端中直接搜索本目录内的服务器（directory-mcp）

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L24: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L25: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 84 --> 101
    line [85, 86, 87, 88, 90, 91, 92, 94, 97, 98, 100]
```

2026-11-19 85 → 2026-12-18 100（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `379373345729` · [字段定义](../../DATASET.md)*
