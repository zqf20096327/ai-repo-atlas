# agent-sh/agent-workspace-linux

⭐ 261 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/agent-sh/agent-workspace-linux) · 个人维护

**为 AI agent 提供独立隐藏 Linux 桌面与浏览器的 MCP 服务器**

通过 MCP stdio 向 agent 提供私有 X11 或原生 Wayland 显示环境，含独立窗口管理器、应用、剪贴板与浏览器，agent 可在其中启动应用、输入、点击、截图与浏览，不占用用户真实桌面。支持 X11、i3、KWin、GNOME、Hyprland、COSMIC 六种后端，提供浮动查看器监视、暂停或停止。提供 doctor 检查依赖、`--id` 命名工作区、GNOME 46 独立运行时准备（需 Docker 与 bubblewrap）。限制：不用于驱动真实桌面（由兄弟项目 computer-use-linux 承担）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP stdio 协议，可与 Claude Code、Codex 等 MCP host 配合
- 六种桌面后端可选，各自私有显示 socket 与 session bus
- GNOME 46 prepared runtime 与宿主版本解耦，用 Docker 准备、bubblewrap 启动
- 浮动查看器可监视、暂停或停止 agent 操作

## 适用场景

- 让 agent 做 GUI 与网页 QA 而不劫持本地桌面和 Chrome 会话
- 后台浏览任务运行在可观看、可停止的一次性浏览器 profile 中
- 为无人值守的长时 agent 提供专属桌面
- 需要随时创建、检查并销毁的干净 Linux 桌面

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A hidden Linux desktop that an AI agent controls over MCP. Your mouse, keyboard, focus and browser stay yours.
> L30: Agents that "use a computer" usually take over *your* screen. They move your mouse, steal focus and drive your logg

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agent-workspace-linux 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 230 --> 262
    line [232, 234, 235, 236, 237, 238, 240, 241, 242, 243, 247, 249, 254, 256, 257, 258, 259, 260, 260]
```

2026-11-28 232 → 2026-12-27 260（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a236611dedbf` · [字段定义](../../DATASET.md)*
