# agent-sh/agent-workspace-linux

⭐ 262 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/agent-sh/agent-workspace-linux) · 个人维护

**为 AI agent 提供隔离 Linux 桌面工作区的 MCP 服务器**

在 Linux 上为 agent 创建隐藏的私有桌面（X11/Wayland）与浏览器：agent 通过 MCP stdio 在其中启动应用、输入、点击、截图和浏览网页，不占用用户真实的桌面、键鼠与浏览器会话。支持六种桌面后端（X11/i3/KWin/GNOME/Hyprland/COSMIC），提供浮动查看器供用户观察、暂停或停止，附带权限上限、一次性配置文件与陈旧层清理机制。通过 npm 包、预编译二进制或源码安装，需 apt 安装 X11 相关系统包。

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

- 六种隔离桌面后端（Xvfb+Openbox、i3、KWin、GNOME 46 准备运行时、Hyprland、COSMIC）
- 通过 MCP stdio 与 Claude Code、Codex 等 MCP host 协作
- 私有显示 socket、会话总线与剪贴板，锁定 Shell 扩展权限
- 提供 doctor 命令检测依赖与后端可用性，浮动查看器可观察/暂停/停止

## 适用场景

- 让 agent 做 GUI 和网页 QA 测试而不劫持我的桌面和 Chrome 会话
- 后台浏览/购物任务在可观察可停止的浏览器中运行
- 需要一台干净的 Linux 桌面来运行、截图并检查应用后销毁
- 长时间无人值守的 agent 需要独立桌面

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A hidden Linux desktop that an AI agent controls over MCP. Your mouse, keyboard, focus and browser stay yours.
> L30: Agents that "use a computer" usually take over *your* screen. They move your mouse, steal focus and drive your logg

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agent-workspace-linux 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 234 --> 263
    line [236, 237, 238, 240, 241, 242, 243, 247, 249, 254, 256, 257, 258, 259, 260, 261, 261]
```

2026-12-04 236 → 2027-01-02 261（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a99a48e8669` · [字段定义](../../DATASET.md)*
