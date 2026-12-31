# shengyanlin/claude-overlay

⭐ 113 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/shengyanlin/claude-overlay) · 个人维护

**悬浮屏幕感知桌面聊天窗，复用你已有的 Claude/Codex/AGY 订阅**

Windows/macOS 上的置顶悬浮聊天窗：每条消息自动附带各显示器（或活动窗口）截图，让背后的编码 agent 基于真实屏幕回答，并可直接编辑打开的文档、改文件、跑命令。通过 Claude Agent SDK / codex app-server / agy acp 启动本机已装的 CLI，使用用户自己的登录与订阅，无需 API key。支持标题栏切换 agent、会话持久化、多实例并行、附件/PDF/Office 文件；默认给 agent 完全权限，可切 Read-only/plan 模式；匿名遥测默认开启可退出。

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

- 每条消息携带各显示器或活动窗口的实时截图
- 启动本机 claude/codex/agy CLI，使用用户自有登录，无 API key
- 标题栏在 Claude Code、Codex、AGY 三个 agent 间切换
- 默认完全权限，可配置 Read-only/plan 模式限制写操作

## 适用场景

- 对着屏幕直接问"这里出了什么问题"而无需复制粘贴报错
- 让 agent 直接修改当前打开的幻灯片或表格
- 在同一悬浮窗里切换并对比多个编码 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: doing. Ask a question and the agent looks at your **real screen** to answer: no
> L167:                        ┌→  Claude Agent SDK      →  your `claude` CLI  →  Anthropic
> L173: The overlay is not an API client. It starts the agent CLI you already have installed and

## 星数曲线

```mermaid
xychart-beta
    title "shengyanlin/claude-overlay 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 103 --> 114
    line [104, 105, 106, 108, 109, 111, 112, 113, 113]
```

2026-12-02 104 → 2026-12-31 113（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `11f6e9266665` · [字段定义](../../DATASET.md)*
