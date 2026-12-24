# string-os/string

⭐ 78 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/string-os/string) · [官网](https://string-os.org) · 组织维护

**面向 AI agent 的应用框架与浏览器：用 Markdown 统一应用/网页/文档操作面**

String 将应用、网页与 Markdown 文档统一为 agent 可用的单一操作面：网站可用 Markdown（SFMD 格式）暴露导航与动作，普通网页则渲染为干净 Markdown，agent 通过 /open、/act、/info 三个核心命令与之交互。运行形态支持 CLI、守护进程（默认端口 3923）或单个 MCP 工具。动作自带 schema 与 next: 提示实现自发现；凭据在 app topic 内以 /set 作用域化管理；本地 webhook 可向 agent 投递事件。通过 Claude Code / Codex 插件或 npm 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /open、/act、/info 三个命令统一操作文档、应用、网页、文件、API 与 shell 会话
- SFMD 格式：普通 Markdown 加导航、动作块与响应约定
- 以单个 MCP 工具 `string` 直接提供 MCP 服务，无需独立 MCP 包
- 动作自发现（/act --help、next: 提示）与作用域化凭据管理

## 适用场景

- 让 agent 像使用应用一样操作暴露 SFMD 动作的网站
- 用同一套命令管理本地文档、shell 会话与已安装应用
- 通过本地 webhook 把事件投递给 agent 处理
- 为人类与 agent 同时提供 HTML + Markdown 双版本的站点

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **An app framework and browser for AI agents.**
> L29: String can run as a CLI, a daemon, or one MCP tool named `string`. The agent

## 星数曲线

```mermaid
xychart-beta
    title "string-os/string 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-11-25 78 → 2026-12-24 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b9bb40437eb1` · [字段定义](../../DATASET.md)*
