# AIAnytime/Awesome-MCP-Servers

⭐ 90 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器目录与可运行的 Python 参考实现教学仓库**

该仓库包含两部分：一是社区构建的 MCP 服务器分类目录，每晚对托管服务器发送真实 MCP 握手检测，站点展示响应状态、认证需求、工具数量及上下文成本；二是教学仓库，提供多个自包含的 Python 服务器实现（weather、pubmed、wiki 等）可克隆运行和复制。由 AI Anytime 维护，社区贡献条目，MIT 许可。目录声明条目列表不构成安全审查。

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

- 每晚对所有托管服务器发送真实 MCP 握手检测存活状态
- 提供 7 个可本地运行的 Python 参考实现（stdio/SSE）
- directory-mcp 支持在 MCP 客户端内按关键词/类别/状态搜索目录
- streamlit MCP Host 示例连接 SSE 服务器并用本地模型汇总

## 适用场景

- 为 AI 助手查找特定类别的 MCP 服务器
- 克隆 weather 等最小示例学习 MCP 服务器开发
- 用参考实现搭建远程 MCP 服务器（HTTP/SSE）

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome MCP Servers
> L19: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L20: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30"]
    y-axis "stars" 78 --> 91
    line [79, 81, 79, 83, 84, 85, 86, 87, 88, 90]
```

2026-10-28 79 → 2026-11-30 90（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `1580ffdb0007` · [字段定义](../../DATASET.md)*
