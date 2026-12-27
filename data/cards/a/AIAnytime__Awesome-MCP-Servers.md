# AIAnytime/Awesome-MCP-Servers

⭐ 109 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器目录：夜间实测每个托管服务器的可用性**

包含两部分：一是社区构建的 MCP 服务器分类目录，站点每晚向每个托管服务器发送真实 MCP 握手，记录其在线状态、是否需要认证、工具数量及工具定义占用的上下文 token，并提供上下文预算计算器与免账号零配置服务器清单；二是可克隆运行的 Python 参考实现（weather、pubmed、SSE 模板等），配有指向 Claude Code/Claude Desktop 的接入命令。目录条目本身不构成安全审查，README 提示连接前自行阅读源码与权限。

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

- 每晚对每个托管服务器发送真实 MCP 握手并记录在线状态与历史
- 展示每个服务器工具的名称、描述、输入 schema 及上下文 token 开销
- 提供上下文预算计算器与免账号可用的服务器清单
- 附 7 个自包含的 Python 参考实现可本地运行

## 适用场景

- 为 AI 助手挑选 MCP 服务器前先查看其实时可用状态与工具清单
- 估算整套 MCP 配置会在每个 prompt 中增加多少 token
- 克隆参考实现学习如何编写自己的 MCP 服务器
- 在 MCP 客户端内搜索本目录找符合关键词与类别的服务器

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
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 86 --> 111
    line [88, 90, 91, 92, 94, 97, 98, 100, 102, 103, 104, 105, 107, 108, 109, 109]
```

2026-11-28 88 → 2026-12-27 109（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fbe36b0fb654` · [字段定义](../../DATASET.md)*
