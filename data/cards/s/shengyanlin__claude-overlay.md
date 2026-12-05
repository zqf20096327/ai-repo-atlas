# shengyanlin/claude-overlay

⭐ 105 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/shengyanlin/claude-overlay) · 个人维护

**面向终端用户的悬浮屏幕感知 Claude Code 聊天窗**

一个置顶悬浮聊天窗口，随消息携带各显示器（或活动窗口）截图，驱动用户已有的 claude CLI 登录运行完整 Claude Code agent，可在订阅内使用而无需 API key；支持粘贴图片、附加 PDF/Word/PowerPoint 文件、多会话持久化、多实例并行、Claude/Codex 一键切换。基于 Python/Tkinter 与 claude-agent-sdk，Windows 与 macOS 通过 setup 脚本安装。默认 PERMISSION_MODE 为 bypassPermissions，README 提示其可无确认编辑文件与运行命令的安全风险，提供只读模式与 plan 模式。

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

- 每条消息携带每显示器最新截图以感知屏幕上下文
- 驱动用户自身 claude CLI 登录，无需 API key
- 可编辑已打开的幻灯片/文档/表格、修改文件并运行命令
- 标题栏一键切换 Claude 或 Codex（各自登录）

## 适用场景

- 在任意应用中直接向 Claude 提问当前屏幕内容
- 让 agent 直接修改正在编辑的文档或表格
- 多任务并行运行多个命名的悬浮对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: **Claude Overlay** is a small always-on-top chat window that floats over whatever you're
> L29: - 👁️ **Sees what you see.** Every message carries a fresh screenshot of each monitor (or
> L147: The overlay is not an API client. It starts the `claude` CLI you already have installed

## 星数曲线

```mermaid
xychart-beta
    title "shengyanlin/claude-overlay 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-12-03", "2026-12-05"]
    y-axis "stars" 95 --> 106
    line [97, 96, 98, 100, 102, 103, 104, 103, 104, 105, 105]
```

2026-11-02 97 → 2026-12-05 105（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `98dc865ea56d` · [字段定义](../../DATASET.md)*
