# noisesfromspace/yap

⭐ 34 · Lua · MIT · 推送 2026-12-23 · [GitHub](https://github.com/noisesfromspace/yap) · [官网](https://git.boers.email/martijn/yap) · 个人维护

**把 LLM agent 会话放进可编辑 Neovim 缓冲区的编码助手**

一个以 Neovim 缓冲区为交互界面的 LLM agent：整个对话是一个可编辑的 Markdown 会话文件，用户可以删除消息、修改回复、撤销后用 :YapFork 分叉出新的会话方向。agent 内置读写文件、运行 bash、抓取 URL 与委派子 agent 的工具，支持 MCP 扩展、运行中转向（steer/queue）、中途切换模型、模板与技能、Run/Deny 审批与 Linux bubblewrap 沙箱。前端为 Lua、后端为 Go（yap serve），需 Neovim 0.13+、Go 与 ripgrep，凭据通过环境变量引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话即 Markdown 文件：编辑/删除/撤销直接决定后续对话内容，:YapFork 分叉会话
- 内置工具：读写文件、运行 bash、抓取 URL、委派带独立会话文件的子 agent，只读调用可并发
- 运行中转向：# @steer / # @queue 消息、运行中切换模型、winbar 显示任务/模型/花费/上下文用量
- Run/Deny 审批、密钥路径拦截，Linux 上 bubblewrap 沙箱与可选会话 jail

## 适用场景

- 在 Neovim 中以对话方式让 agent 修改代码与执行命令
- 以编辑文本的方式回溯、修改并分叉 agent 对话方向
- 通过 MCP 服务器扩展网页搜索、GitHub、浏览器控制等工具
- 在 Linux 沙箱/jail 中受限运行 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM agent whose conversation is an editable Neovim buffer. Yap can edit
> L100: 2. Configure a provider in `${XDG_CONFIG_HOME:-$HOME/.config}/yap/settings.json`:
> L128: Native providers include OpenAI, Anthropic, Gemini, and DeepSeek. Other

## 星数曲线

```mermaid
xychart-beta
    title "noisesfromspace/yap 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 22 --> 35
    line [23, 30, 32, 34, 34]
```

2026-12-20 23 → 2026-12-25 34（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f6bf8cae3edb` · [字段定义](../../DATASET.md)*
