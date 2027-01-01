# AIAnytime/Awesome-MCP-Servers

⭐ 113 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器目录与可运行的 Python 参考实现合集**

由 AI Anytime 维护的 Model Context Protocol 服务器目录，两部分内容：一是分类收录社区 MCP 服务器的清单，托管站点每夜对每个收录服务器发起真实 MCP 握手，展示在线状态、认证需求、工具数量及工具定义的上下文 token 开销，并提供上下文预算计算器与免注册服务器列表；二是教学仓库，包含 7 个可克隆运行的 Python 参考实现（天气、PubMed 检索、Wikipedia 转换、远程 SSE 模板、目录检索、Streamlit MCP 宿主等），每个目录自包含并附独立 README。MIT 许可，社区贡献纳入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每夜对收录的 MCP 服务器执行真实 MCP 握手，记录在线/需认证/下线状态与 uptime 历史
- 展示每个服务器的工具名称、描述、输入 schema 及工具定义占用的 token 数
- 7 个自包含的 Python 参考实现（stdio/SSE/HTTP），附快速启动命令
- 提供从 MCP 客户端内检索本目录的 directory-mcp 服务器

## 适用场景

- 接入 MCP 前先查看目标服务器是否在线、需要哪些认证、占用多少上下文
- 克隆 weather 或 http-sse-mcp-starter 示例学习编写自己的 MCP 服务器
- 为 Claude Code/Claude Desktop 寻找可复制粘贴安装命令的 MCP 服务器
- 用 Streamlit 示例搭建本地 Ollama 模型驱动的 MCP 宿主

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: **A directory of Model Context Protocol servers that checks every hosted server nightly — plus runnable reference im
> L24: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L25: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 115
    line [91, 92, 94, 97, 98, 100, 102, 103, 104, 105, 107, 108, 109, 111, 113, 113]
```

2026-12-03 91 → 2027-01-01 113（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `05f845e735f5` · [字段定义](../../DATASET.md)*
