# alvinunreal/tmuxai

⭐ 1,997 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/alvinunreal/tmuxai) · [官网](https://tmuxai.dev) · 个人维护

**tmux 内的 AI 终端助手：读取面板内容并代执行命令**

运行在 tmux 会话内的终端 AI 助手，通过读取当前窗口所有面板的可见内容获取上下文，用聊天面板交互，并可在专属执行面板代用户运行命令。提供 Observe/Prepare/Watch 三种模式：默认 Observe 按建议-确认流程执行命令并回读输出，Prepare 模式改造 shell 提示符以精确跟踪命令完成与退出码，Watch 模式持续监控面板并按目标给出建议。含上下文压缩、Markdown 知识库加载、命令白/黑名单与风险提示机制。需已安装 tmux，通过 YAML 配置模型提供商与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 tmux 全部面板内容作为上下文，不改变用户现有工作流
- 命令执行带白/黑名单与确认提示，Prepare 模式精确跟踪命令完成
- 上下文达 80% 阈值自动 squashing 压缩历史，可手动触发
- Markdown 知识库文件可加载或启动时自动注入上下文

## 适用场景

- 在多面板 tmux 会话中让 AI 结合屏幕上的实际内容解答问题
- 让 AI 代为执行命令并跟踪输出继续协助
- 用 Watch 模式让 AI 监控终端并提示更高效的命令或错误

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L37: TmuxAI is an intelligent terminal assistant that lives inside your tmux sessions. Unlike other CLI AI tools, TmuxAI
> L103:        provider: openrouter  # openrouter, openai or azure

## 星数曲线

```mermaid
xychart-beta
    title "alvinunreal/tmuxai 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1983 --> 1999
    line [1984, 1985, 1986, 1987, 1988, 1990, 1991, 1993, 1994, 1995, 1996, 1997, 1996, 1997, 1998, 1997, 1997]
```

2026-11-27 1,984 → 2026-12-26 1,997（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `407521b75b21` · [字段定义](../../DATASET.md)*
