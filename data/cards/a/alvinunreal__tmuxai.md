# alvinunreal/tmuxai

⭐ 1,999 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/alvinunreal/tmuxai) · [官网](https://tmuxai.dev) · 组织维护

**给 tmux 用户一个读取面板内容的终端 AI 助手**

运行在 tmux 会话内的终端 AI 助手：读取当前窗口所有面板的可见内容作为上下文，通过独立聊天面板交互，可在经确认后在执行面板代为运行命令。默认观察模式基于固定等待间隔；Prepare 模式通过定制 shell 提示符精确追踪命令执行（支持 bash/zsh/fish）；Watch 模式周期性监控面板活动并按目标给出建议。提供 squash 上下文压缩、markdown 知识库加载、外部编辑器多行输入。依赖 tmux，仅支持 Unix 系统，需在配置文件中填入模型 API key。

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

- 读取 tmux 多面板内容作为上下文，不改变现有工作流
- 命令执行前白/黑名单匹配与确认机制，含风险指示符
- Prepare 模式定制 shell 提示符追踪命令退出码与输出
- Watch 模式持续监控终端活动并按目标给出建议

## 适用场景

- 在 tmux 里让 AI 读取当前面板内容并代为执行命令
- 学习更高效的 shell 命令写法
- 监控日志输出中的错误并获取修复建议
- 把团队工作流沉淀为 markdown 知识库供会话加载

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L37: TmuxAI is an intelligent terminal assistant that lives inside your tmux sessions. Unlike other CLI AI tools, TmuxAI
> L89: TmuxAI reads its configuration from `~/.config/tmuxai/config.yaml`. To get running, create the file with a model en
> L103:        provider: openrouter  # openrouter, openai or azure

## 星数曲线

```mermaid
xychart-beta
    title "alvinunreal/tmuxai 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1985 --> 2000
    line [1986, 1987, 1988, 1990, 1991, 1993, 1994, 1995, 1996, 1997, 1996, 1997, 1998, 1997, 1998, 1996, 1999, 1999]
```

2026-12-03 1,986 → 2027-01-01 1,999（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1a6c5d823e5a` · [字段定义](../../DATASET.md)*
