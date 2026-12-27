# noisesfromspace/yap

⭐ 34 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**让 LLM agent 对话成为可编辑 Neovim 缓冲区的编码代理插件**

以 Neovim 插件形式提供的 LLM agent：对话即 Markdown 缓冲区，用户可直接编辑、删除消息或撤销来改变 agent 走向，并可用 :YapFork 分叉会话。Agent 内置读写文件、运行 bash、抓取 URL、委派子 agent 等工具，支持 MCP 扩展、流式回复、运行中转向（steer/queue）与会话内切换模型。架构为 Lua 前端加 Go 后端（yap serve）。需要 Neovim 0.13+、Go 编译后端与 ripgrep；Linux 上可选 bubblewrap 沙箱，无沙箱时 bash 不受隔离运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话即可编辑 Markdown 缓冲区，编辑/撤销/分叉会话均生效
- 内置文件读写、bash、URL 抓取与子 agent 委派工具，只读调用可并发
- 支持 steer/queue 运行中转向与会话内切换模型，winbar 显示任务、花费与上下文用量
- 原生接入 OpenAI、Anthropic、Gemini、DeepSeek，兼容 OpenAI 兼容端点与 MCP

## 适用场景

- 在 Neovim 里用对话驱动 agent 修改代码文件与执行命令
- 通过编辑对话内容回溯或改变 agent 的工作方向
- 用 MCP 扩展网页搜索、GitHub 操作等工具能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L63: Built-in tools read and edit files, run bash, fetch URLs, and delegate work
> L90: You need Neovim 0.13 or newer, Go to build the backend, and `rg` (ripgrep) on

## 星数曲线

```mermaid
xychart-beta
    title "noisesfromspace/yap 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 22 --> 35
    line [23, 30, 32, 34, 34]
```

2026-12-20 23 → 2026-12-27 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea43e849fb13` · [字段定义](../../DATASET.md)*
