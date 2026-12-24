# noisesfromspace/yap

⭐ 34 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**以 Neovim 缓冲区为对话载体的 LLM 编码 agent**

将 LLM agent 的对话实现为可编辑的 Neovim Markdown 缓冲区：删除消息即从下轮发送中移除，编辑回复后模型从修改版本继续，支持 undo 回溯与 :YapFork 分叉会话。内置工具可读写文件、运行 bash、抓取 URL 并委派子 agent；支持 MCP 扩展、运行中转向（steer/queue）与模型切换。架构为 Lua 前端加每会话一个 Go 后端。需 Neovim 0.13+、Go 构建后端、ripgrep；Linux 沙箱依赖 bubblewrap（可选）。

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

- 会话即可编辑的 Markdown 文件，删除/编辑消息改变后续生成
- 内置文件读写、bash 执行、URL 抓取与子 agent 委派，支持 MCP 服务器
- 运行中 steer/queue 消息与会话内模型切换
- 破坏性命令与密钥路径需 Run/Deny 批准，Linux 提供 bubblewrap 沙箱

## 适用场景

- 在熟悉的 Neovim 编辑流程中与编码 agent 协作改代码
- 通过编辑对话内容控制 agent 的走向并分叉尝试不同方案
- 接入 MCP 服务器扩展网页搜索、GitHub 等工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L74: Built-in tools read and edit files, run bash, fetch URLs, and delegate work
> L234: Each session has a Lua frontend in Neovim and its own Go backend

## 星数曲线

```mermaid
xychart-beta
    title "noisesfromspace/yap 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 22 --> 35
    line [23, 30, 32, 34]
```

2026-12-20 23 → 2026-12-24 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e77a0774e0d1` · [字段定义](../../DATASET.md)*
