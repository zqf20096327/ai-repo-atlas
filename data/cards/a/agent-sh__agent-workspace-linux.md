# agent-sh/agent-workspace-linux

⭐ 238 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/agent-sh/agent-workspace-linux) · 个人维护

**给 AI agent 提供隔离 Linux 桌面工作区的 MCP 服务器**

通过 MCP（stdio）向 agent 提供其专属的隐藏 Linux 桌面：私有 X11 或 Wayland 显示、独立窗口管理器/合成器、剪贴板与浏览器，agent 可在其中启动应用、打字、点击、截图和浏览，宿主机的鼠标、键盘、焦点与浏览器不受影响。支持 X11、i3、KWin、GNOME、Hyprland、COSMIC 六种后端，并提供悬浮查看器供用户观察、暂停或停止。以 npm 包、预编译二进制或源码安装，需先安装 X11 等系统包；GNOME 46 运行时准备需 Docker 与 bubblewrap。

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

- 六种桌面后端（X11/i3/KWin/GNOME/Hyprland/COSMIC）可按会话选择
- 通过 MCP over stdio 接入 Claude Code、Codex 等 MCP 宿主
- 工作区专属 Chrome 与 loopback DevTools 的浏览器自动化命令
- GNOME 46 独立运行时可脱离宿主 GNOME 版本准备，使用缓存镜像启动

## 适用场景

- 让 agent 测试 GUI 应用或网站而不占用你的桌面和 Chrome 会话
- 后台网页浏览/购物任务在可观察可停止的隔离浏览器中进行
- 为无人值守的长任务 agent 提供专属桌面
- 需要干净的 Linux 桌面运行、截图并检查应用后销毁

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A hidden Linux desktop that an AI agent controls over MCP. Your mouse, keyboard, focus and browser stay yours.
> L29: Agents that "use a computer" usually take over *your* screen. They move your mouse, steal focus and drive your logg
> L65: **3. Register the MCP server.** Run `command -v agent-workspace-linux` and use its absolute path as `command` in yo

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agent-workspace-linux 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 191 --> 242
    line [195, 215, 216, 217, 219, 220, 221, 222, 224, 225, 227, 228, 229, 230, 232, 234, 235, 236, 237, 238, 238]
```

2026-11-07 195 → 2026-12-07 238（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `da95e0c90e9b` · [字段定义](../../DATASET.md)*
