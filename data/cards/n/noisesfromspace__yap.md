# noisesfromspace/yap

⭐ 30 · Lua · MIT · 推送 2026-12-20 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**以 Neovim 缓冲区为对话载体的 LLM agent 工具**

将 LLM agent 会话实现为可编辑的 Neovim Markdown 缓冲区：删除或修改消息后，下一次发送以缓冲区内容为准；支持撤销回溯与 `:YapFork` 分叉会话。agent 可读写文件、运行 bash、抓取 URL 并委派子 agent，MCP 服务器可扩展工具。架构为 Lua 前端加每会话一个 Go 后端（yap serve）。需 Neovim 0.13+、Go 构建与 ripgrep；Linux 上无 bubblewrap 时 bash 沙箱不生效。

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

- 对话即文件：会话为可写 Markdown，支持编辑、撤销与分叉
- 运行中转向：steer/queue 消息与不中断的模型切换
- 内置文件编辑、bash、URL 抓取、子 agent 委派，支持 MCP 工具扩展
- 破坏性命令需 Run/Deny 审批，凭据经环境变量引用

## 适用场景

- 在 Neovim 内以编辑文本的方式与 LLM agent 协作改代码
- 通过编辑会话记录修正或重定向 agent 的方向
- 用子 agent 并行拆分任务并查看其耗时与开销

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L74: Built-in tools read and edit files, run bash, fetch URLs, and delegate work
> L228: Each session has a Lua frontend in Neovim and its own Go backend

## 星数曲线

```mermaid
xychart-beta
    title "noisesfromspace/yap 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 22 --> 31
    line [23, 30, 30]
```

2026-12-20 23 → 2026-12-22 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `08c473f0771e` · [字段定义](../../DATASET.md)*
