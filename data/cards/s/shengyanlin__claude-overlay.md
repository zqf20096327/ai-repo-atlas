# shengyanlin/claude-overlay

⭐ 111 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/shengyanlin/claude-overlay) · 个人维护

**悬浮屏感知的 Claude Code 聊天窗口：读屏作答并代为操作**

一个置顶悬浮聊天窗，随消息携带各显示器截图，让 Claude Code agent 看到真实屏幕作答，并可编辑打开的文档/表格/幻灯片、改文件、执行命令。驱动用户已有的 claude CLI 登录，使用现有订阅，无需 API key；标题栏切换可用 OpenAI Codex 或 Google AGY。基于 Tkinter 与 claude-agent-sdk，Windows 10/11 与 macOS 可用，默认 bypassPermissions，需注意其可自主改文件的安全提示，另支持只读模式与遥测退出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条消息携带显示器截图，屏幕感知回答
- 运行完整 Claude Code agent，可编辑文件与执行命令
- 复用用户自有 claude/codex/agy CLI 登录与订阅，无 API key
- 会话重启可恢复，支持多实例与文件/图片附件

## 适用场景

- 不切换窗口向 Claude 提问当前屏幕上的报错
- 让 agent 直接修改打开的幻灯片或表格
- 在自有 Claude 订阅额度内使用桌面悬浮助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: **Claude Overlay** is a small always-on-top chat window that floats over whatever you're
> L149: Overlay (Tkinter UI)  →  claude-agent-sdk  →  your `claude` CLI  →  Anthropic
> L155: The overlay is not an API client. It starts the CLI you already have installed

## 星数曲线

```mermaid
xychart-beta
    title "shengyanlin/claude-overlay 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 103 --> 112
    line [104, 105, 106, 108, 109, 111, 111]
```

2026-11-24 104 → 2026-12-23 111（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dfc6a69d366a` · [字段定义](../../DATASET.md)*
