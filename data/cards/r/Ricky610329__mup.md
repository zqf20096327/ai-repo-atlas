# Ricky610329/mup

⭐ 12 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Ricky610329/mup) · [官网](https://www.npmjs.com/package/mup-mcp-server) · 个人维护 · 中文 README

**给 LLM 聊天嵌入可交互 UI 组件的协议**

MUP（Model UI Protocol）定义一种嵌入 LLM 聊天界面的交互式 UI 组件：每个 MUP 是单个 .html 文件，捆绑界面与可调用函数，用户点击操作、LLM 通过函数调用操作，双方动作互相上报。仓库提供 13 个内置 MUP（幻灯片、PDF 阅读器、棋盘、星图等）、MCP server、无需 MCP 客户端的独立 agent 主机（直连 Anthropic/OpenAI API），并支持 agent 按请求编写并校验新 MUP。面向非开发者与开发者两类使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MUP 为单个 .html 文件，无构建步骤、无框架、无 SDK
- 用户与 LLM 共享同一组函数与状态，动作互相上报
- 提供 MCP server 与独立 agent 两种运行形态
- agent 可按请求编写新 MUP，校验并报告错误直至可用

## 适用场景

- 在聊天界面用点击、拖拽代替文字命令使用 agent 能力
- 让 AI 现场生成并加载新的交互组件（如抽奖转盘、流程图）
- 与 Claude 协作迭代开发单个 MUP 并热重载调试

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L39: A **MUP** is an interactive UI component that lives inside an LLM chat interface. (Earlier documents and some code 
> L62: - **Real-time actions.** What the user does is queued for the LLM by default. A MUP can list the few actions that n
> L127: `mup-agent` is a host that needs no MCP client: it talks to the Anthropic or OpenAI API directly, and you chat wit

## 星数曲线

```mermaid
xychart-beta
    title "Ricky610329/mup 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-11"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-06 11 → 2026-12-11 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `47de63195983` · [字段定义](../../DATASET.md)*
