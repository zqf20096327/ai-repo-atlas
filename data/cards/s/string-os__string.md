# string-os/string

⭐ 78 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/string-os/string) · [官网](https://string-os.org) · 组织维护

**AI agent 的 Markdown 应用框架与浏览器，统一开放/调用界面**

String 将应用、网页与 Markdown 文档统一为同一套 agent 交互界面：网站以 Markdown 暴露导航与动作，普通网页渲染为 Markdown，本地文件、API、shell 会话共用 /open、/act、/info 三条命令。定义 SFMD 格式（带动作块与响应约定的 Markdown），运行时负责发现、参数解析、执行、输出包裹、状态与凭据管理。可以 CLI、守护进程（默认端口 3923）或单个 MCP 工具运行，支持 Claude Code/Codex 插件安装与 npm 全局安装，本地 shell 命令仅限本地文件与本地应用触发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /open、/act、/info 三命令统一操作文档、应用、网页、文件、API 与 shell
- SFMD Markdown 格式带动作块与自发现机制（/act --help、next: 提示）
- 直接内建 MCP server，无需单独 MCP 包
- 凭据经 /set 在应用 topic 内作用域化，不进入 agent 提示词

## 适用场景

- 让 agent 像用应用一样操作网页和本地文档
- 把 Markdown 文件安装为可执行的 agent 应用
- 为多个本地 agent 提供统一的 CLI/MCP 交互面

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **An app framework and browser for AI agents.**
> L28: String can run as a CLI, a daemon, or one MCP tool named `string`. The agent
> L64: String calls this format **SFMD**: String Flavored Markdown. It is normal

## 星数曲线

```mermaid
xychart-beta
    title "string-os/string 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-11-12 78 → 2026-12-11 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bcf69019c1d3` · [字段定义](../../DATASET.md)*
