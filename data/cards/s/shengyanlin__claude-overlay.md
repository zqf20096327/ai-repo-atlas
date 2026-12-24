# shengyanlin/claude-overlay

⭐ 112 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/shengyanlin/claude-overlay) · 个人维护

**面向 Windows/macOS 用户的屏幕感知悬浮 Claude Code 聊天窗口**

一个置顶悬浮聊天窗口，漂浮在当前应用之上；每条消息自动附带各显示器（或活动窗口）的截图，由 Claude Code agent 基于屏幕内容回答，并可编辑打开的文档、修改文件、运行命令。通过驱动用户已有的 claude CLI 登录运行，无需 API key。标题栏可切换 OpenAI Codex 与 Google AGY 后端。依赖 Python 3.10+ 与对应 CLI 登录；默认权限模式为 bypassPermissions，README 提供只读与 plan 模式的安全说明，并含匿名遥测（可关闭）。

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

- 每条消息自动携带屏幕截图（支持仅活动窗口）
- 运行完整 Claude Code agent，可编辑文件与运行命令
- 标题栏一键切换 Claude / Codex / AGY 三种后端
- 多实例同时运行，会话重启后可恢复

## 适用场景

- 在不切换窗口的情况下就当前屏幕内容提问
- 让 agent 直接修改当前打开的幻灯片或表格
- 粘贴图片或附上 PDF/Word/PPT 文件进行问答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: **Claude Overlay** is a small always-on-top chat window that floats over whatever you're
> L18: error messages, no describing what you're staring at, no alt-tabbing. It runs the full
> L155: The overlay is not an API client. It starts the CLI you already have installed

## 星数曲线

```mermaid
xychart-beta
    title "shengyanlin/claude-overlay 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 103 --> 113
    line [104, 105, 106, 108, 109, 111, 112]
```

2026-11-25 104 → 2026-12-24 112（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a8dbeb6420f7` · [字段定义](../../DATASET.md)*
