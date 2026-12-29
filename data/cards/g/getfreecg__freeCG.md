# getfreecg/freeCG

⭐ 6 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/getfreecg/freeCG) · [官网](https://getfreecg.github.io/) · 个人维护

**为编码 Agent 提供本地代码图的索引工具（MCP server+CLI）**

freeCG 用 Rust 实现的单一原生程序，把 Git checkout 索引为函数、类型、文件及其链接构成的图，供编码 Agent 通过 MCP 查询调用关系、影响范围并一次拿到源码。支持 44 种语言，索引结果以各语言编译器/类型检查器为裁判进行校验。只需 Git，无需 Node、数据库或云账号，代码保留在本地；提供 CLI 命令、浏览器 dashboard，以及可选的团队共享索引 server（可用 PostgreSQL）。安装方式为下载 Windows/Linux/macOS 预编译版本，或安装 Claude Code/Codex/Gemini CLI 等插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Git checkout 索引为代码图，MCP server 供 Agent 一次查询返回源码
- 44 种语言索引，链接经各语言编译器/类型检查器校验
- 单程序依赖仅 Git，本地运行，代码不出机器
- 可选团队 server 共享索引，支持 PostgreSQL 存储

## 适用场景

- 让编码 Agent 直接查询谁调用某函数、改动影响哪些代码
- 本地浏览仓库的符号定义与引用关系
- 团队共享一份代码索引减少重复索引

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A map of your code for coding agents. Local, fast and checked against real compilers.
> L10: freeCG indexes a Git checkout into a graph of functions, types, files and the links between them. Your agent then a
> L23: {"mcpServers": {"freecg": {"command": "freecg", "args": ["mcp"]}}}

## 星数曲线

```mermaid
xychart-beta
    title "getfreecg/freeCG 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-24 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f1833169c89d` · [字段定义](../../DATASET.md)*
