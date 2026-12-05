# AIAnytime/Awesome-MCP-Servers

⭐ 91 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器编目清单加可运行的 Python 参考实现**

该仓库包含两部分：一是分类的 MCP 服务器社区目录，托管站点每夜对收录服务器发送真实 MCP 握手，展示在线状态、鉴权要求、工具数量与工具定义占用的上下文 token，并提供上下文预算计算器和免账号服务器清单；二是教学仓库，提供 7 个可克隆运行的 Python 参考实现（天气、LinkedIn、PubMed、Wikipedia、SSE 模板等），其中含一个用本地 Ollama 模型做摘要的 Streamlit MCP host。面向要接入或编写 MCP 服务器的开发者。目录声明列表本身不做安全审查。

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

- 每夜对托管服务器做真实 MCP 握手并记录在线状态与 uptime 历史
- 展示每个服务器工具的名称、描述、输入 schema 及上下文 token 开销
- 7 个自包含的 Python 参考实现，可本地运行与复制
- 提供 context budget 计算器与 copy-paste 安装命令

## 适用场景

- 接入 AI 助手前查看某个 MCP 服务器当前是否在线、需要什么鉴权
- 评估一套 MCP 配置会占用多少上下文 token
- 克隆最小示例学习如何编写自己的 MCP 服务器
- 在 MCP 客户端内按关键词和状态搜索可用服务器

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **A directory of Model Context Protocol servers that checks every hosted server nightly — plus runnable reference im
> L24: 1. **A directory** — a categorized list of MCP servers the community has built and shipped. Every hosted server is 
> L25: 2. **A teaching repo** — small, readable server implementations in Python you can clone, run, and copy from.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/Awesome-MCP-Servers 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 78 --> 92
    line [81, 79, 83, 84, 85, 86, 87, 88, 90, 91, 91]
```

2026-11-02 81 → 2026-12-05 91（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `adbd589b8ac3` · [字段定义](../../DATASET.md)*
