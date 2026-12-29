# albertwujj/agent-term

⭐ 14 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/albertwujj/agent-term) · 个人维护

**为 CLI 编码 agent 设计的终端与桌面应用，macOS/Windows WSL 运行**

AgentTerm 是一个同时具备终端与桌面应用形态的工具，用于承载 Claude Code、Codex 等 CLI agent 的会话。关键机制包括：每个活动会话独立窗口与 Dock/任务栏入口、会话选择器按提示词或标题检索与恢复、终端内划词评论并把精确引用发给 agent、Chrome 扩展让终端侧栏跟随 PR 页面、Markdown 文档上直接改写文字传达修改意图、@produce-review.md 生成 agent 改动的审阅视图。基于 Electron、xterm.js 和 node-pty 运行 CLI；手机伴侣需自建 relay，语音回复需录音与转录。仅支持从源码运行，平台为 macOS 与 Windows WSL。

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

- 每会话独立窗口与 Dock tile/任务栏按钮，后台会话可恢复
- 终端划词评论：把精确引用与上下文发给 agent
- Chrome 扩展使终端跟随 PR 页面移动到侧栏
- @produce-review.md 生成 agent 改动的审阅并标记待确认决策

## 适用场景

- 在同一个窗口里并排查看设计文档与 agent 会话
- 在浏览器中查看 PR 时让 agent 解答 reviewer 的问题
- 对 agent 的代码改动做人工审阅与逐行追问
- 通过手机查看并回复正在运行的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: AgentTerm is both a full terminal and a versatile desktop app. Designed for focus, it keeps your conversation with C
> L114: AgentTerm runs your CLI in your shell using Electron, xterm.js and node-pty. It recognizes file paths and review l

## 星数曲线

```mermaid
xychart-beta
    title "albertwujj/agent-term 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-16", "2026-12-18", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `aba18fa0ce4b` · [字段定义](../../DATASET.md)*
