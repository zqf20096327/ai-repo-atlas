# noisesfromspace/yap

⭐ 30 · Lua · MIT · 推送 2026-12-20 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**以 Neovim 缓冲区为对话载体的 LLM agent 插件**

将 LLM agent 的对话放在可编辑的 Neovim Markdown 缓冲区中：Markdown 即对话的唯一事实源，可删改消息、undo 回溯、:YapFork 分叉会话。Go 后端（yap serve）调用模型并执行工具（读写文件、bash、抓取 URL、子代理），结果流式回写缓冲区；支持 # @steer/# @queue 运行中改向、MCP 服务器扩展工具、气泡沙箱与 Run/Deny 审批。需要 Neovim 0.13+、Go 构建后端与 ripgrep；Linux 无 bubblewrap 时 bash 不隔离。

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

- 对话即 Markdown 文件：编辑、undo、:YapFork 分叉均改变后续走向
- 运行中转向：steer/queue 消息与回合中途切换模型
- 内置工具 + MCP 服务器（lazy 加载），只读调用可并发
- 破坏性命令 Run/Deny 审批，Linux bubblewrap bash 沙箱与可选会话 jail

## 适用场景

- 在 Neovim 里让 agent 直接读写代码文件并执行命令
- 通过编辑对话记录来修正或回溯 agent 的方向
- 用 MCP 服务器给 agent 增加网页搜索、GitHub、浏览器操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L97: You need Neovim 0.13 or newer, Go to build the backend, and `rg` (ripgrep) on
> L218: Each session has a Lua frontend in Neovim and its own Go backend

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98940c3cf591` · [字段定义](../../DATASET.md)*
