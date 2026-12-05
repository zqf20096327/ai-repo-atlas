# AIAnytime/Awesome-MCP-Servers

⭐ 91 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AIAnytime/Awesome-MCP-Servers) · [官网](https://mcp.aianytime.net) · 组织维护

**MCP 服务器目录加 Python 参考实现的教学仓库**

仓库包含两部分：一是按类别组织的社区 MCP 服务器目录，托管服务器每晚接收真实 MCP 握手检测，站点展示存活状态、是否需要认证、工具数量及其 token 上下文开销，并提供复制粘贴的安装命令与上下文预算计算器；二是多个可本地运行的 Python 参考实现（weather、pubmed、wiki、HTTP/SSE 模板、Streamlit host 等），供克隆、运行与复制学习。目录声明清单本身不是安全审查，提示用户自行阅读源码与权限。MIT 许可。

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

- 托管服务器每晚 MCP 握手检测，输出存活状态与 uptime 历史
- 展示每个服务器的工具列表、输入 schema 与上下文 token 开销
- 提供上下文预算计算器与免账号零配置服务器清单
- 7 个自包含的 Python 参考实现可本地运行

## 适用场景

- 为 MCP 客户端挑选当前可用的服务器并查看工具开销
- 克隆示例工程学习编写 stdio 与 HTTP/SSE MCP 服务器
- 接入前核验某个 MCP 服务器是否在线及需要何种认证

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `26f272b5ea8f` · [字段定义](../../DATASET.md)*
