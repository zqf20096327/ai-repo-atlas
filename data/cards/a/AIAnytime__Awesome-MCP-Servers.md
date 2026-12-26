# AIAnytime/Awesome-MCP-Servers

⭐ 109 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器策展目录 + Python 参考实现教学仓库**

由 AI Anytime 维护的 Model Context Protocol 服务器目录仓库，包含两部分：一是分类的社区 MCP 服务器清单，托管服务器每晚接收真实 MCP 握手检测，站点展示在线状态、需授权情况、工具数量及工具定义的上下文 token 开销，并提供一键安装命令；二是多个 Python 参考实现（天气、PubMed 检索、Wikipedia 转 Markdown、SSE 模板、Streamlit MCP 宿主等），可本地克隆运行，配套 Claude Code/Claude Desktop 接入说明与 YouTube 教程播放列表。目录注明列表不代表安全审查。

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

- 每晚对每个托管服务器发送真实 MCP 握手，记录在线状态与正常运行历史
- 展示每个服务器的工具名称、描述、输入 schema 及上下文 token 开销，附上下文预算计算器
- 7 个自包含的 Python 参考实现可克隆运行（stdio/SSE/远程 MCP host）
- 提供免账号、零配置可用的服务器清单

## 适用场景

- 为 Claude Code/Claude Desktop 等客户端挑选 MCP 服务器前查看其可用状态与工具开销
- 从 weather 和 http-sse-mcp-starter 等小示例学习 MCP server 的写法
- 给 AI 助手接入天气预警、PubMed 检索、维基百科阅读等工具
- 计算整套 MCP 配置对 prompt 上下文的占用

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome MCP Servers
> L24: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L25: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 86 --> 111
    line [88, 90, 91, 92, 94, 97, 98, 100, 102, 103, 104, 105, 107, 108, 109]
```

2026-11-27 88 → 2026-12-26 109（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `b6a77a067091` · [字段定义](../../DATASET.md)*
