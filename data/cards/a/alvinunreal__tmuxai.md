# alvinunreal/tmuxai

⭐ 1,998 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/alvinunreal/tmuxai) · [官网](https://tmuxai.dev) · 组织维护

**tmux 内的 AI 终端助手：读屏上下文、代执行命令**

运行在 tmux 会话内的 AI 助手，读取当前窗口所有 pane 的可见内容作为上下文，通过专用聊天 pane 交互，可在用户确认后在指定 Exec Pane 中执行命令。默认 Observe Mode 按 wait_interval 轮询捕获输出，可选 Prepare Mode 定制 shell 提示符以精确追踪命令完成（支持 bash/zsh/fish），另有 Watch Mode 持续监控并给建议。上下文管理采用 squashing 摘要机制，支持 Markdown 知识库注入。系统依赖仅 tmux，支持 Linux/macOS，通过安装脚本、预编译二进制或 go install 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 tmux 多 pane 可见内容作为对话上下文
- Observe/Prepare/Watch 三种工作模式，命令执行需确认并可配白/黑名单
- Squashing 上下文压缩与 /info token 用量查看
- Markdown 知识库可手动或自动加载进会话上下文

## 适用场景

- 在不改变现有终端工作流的情况下获得 AI 帮助
- 让 AI 根据屏幕内容建议并代为执行命令
- 监控终端输出以发现错误并获得修复建议
- 沉淀团队常用工作流为知识库跨会话复用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L31: TmuxAI is an intelligent terminal assistant that lives inside your tmux sessions. Unlike other CLI AI tools, TmuxAI
> L83: TmuxAI reads its configuration from `~/.config/tmuxai/config.yaml`. To get running, create the file with a model en
> L97:        provider: openrouter  # openrouter, openai or azure

## 星数曲线

```mermaid
xychart-beta
    title "alvinunreal/tmuxai 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1982 --> 1999
    line [1984, 1983, 1984, 1985, 1986, 1987, 1988, 1990, 1991, 1993, 1994, 1995, 1996, 1997, 1996, 1997, 1998]
```

2026-11-25 1,984 → 2026-12-24 1,998（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9e70802c291e` · [字段定义](../../DATASET.md)*
