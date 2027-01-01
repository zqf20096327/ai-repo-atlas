# AIAnytime/Awesome-MCP-Servers

⭐ 113 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器分类目录+可运行的 Python 参考实现教学仓库**

面向需要为 AI 助手接入工具与数据的开发者：一部分是社区 MCP 服务器分类目录，托管服务器每晚接收真实 MCP 握手检测，站点展示在线状态、需认证情况、工具数量及工具定义占用的上下文 token，并提供上下文预算计算器与免账号零配置服务器清单；另一部分是教学仓库，含 7 个自包含的 Python 参考实现（天气、PubMed、Wikipedia、HTTP/SSE 模板、目录搜索、Streamlit MCP 宿主等）。目录条目本身不构成安全审查，README 提示用户自行阅读源码与权限。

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

- 每晚对托管服务器执行真实 MCP 握手的存活检测与历史 uptime
- 展示每个服务器的工具 schema 及其每 prompt 的 token 开销，附上下文预算计算器
- 7 个可本地运行的 Python 参考实现，含 stdio、HTTP/SSE、Streamlit 宿主示例
- 免账号、零配置即可使用的服务器清单与复制即用的安装命令

## 适用场景

- 为 Claude Code/Claude Desktop 等客户端挑选可用的 MCP 服务器
- 学习如何编写自己的 MCP 服务器（stdio 或远程 HTTP/SSE）
- 接入前评估某 MCP 服务器的工具集会占用多少上下文
- 在 MCP 客户端内搜索本目录中的服务器

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `e901d3b51326` · [字段定义](../../DATASET.md)*
