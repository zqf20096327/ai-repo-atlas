# noisesfromspace/yap

⭐ 34 · Lua · MIT · 推送 2026-12-26 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**以 Neovim 缓冲区为对话载体的 LLM 编码 Agent**

将 LLM Agent 的对话嵌入一个可编辑的 Neovim Markdown 缓冲区：删除或修改消息后，下一次发送以编辑后的内容为准，支持 undo 回溯与 :YapFork 分叉会话。Agent 可读写文件、运行 bash（Linux 下可选 bubblewrap 沙箱）、抓取 URL 并委派子 Agent，支持 MCP 服务器扩充工具。架构为 Lua 前端加 Go 后端（yap serve），需要 Neovim 0.13+、Go 与 ripgrep；破坏性命令须经 Run/Deny 批准。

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

- 对话即文件：会话为可编辑 Markdown 缓冲区，编辑内容决定后续上下文
- 运行中可转向：steer/queue 消息与运行中切换模型
- 内置文件读写、bash、抓取与子 Agent 工具，支持 MCP 扩展
- Run/Deny 审批门与可选 bubblewrap 沙箱、Nix session jail

## 适用场景

- 在 Neovim 中以编辑文本的方式与编码 Agent 协作
- 需要中途修改或回溯 Agent 对话方向的开发流程
- 在受限沙箱环境中运行会执行命令的 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L64: Built-in tools read and edit files, run bash, fetch URLs, and delegate work
> L129: Native providers include OpenAI, Anthropic, Gemini, and DeepSeek. Other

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8398e4a10394` · [字段定义](../../DATASET.md)*
