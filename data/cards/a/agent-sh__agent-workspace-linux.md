# agent-sh/agent-workspace-linux

⭐ 257 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/agent-sh/agent-workspace-linux) · 个人维护

**给 AI agent 提供隔离 Linux 桌面与浏览器，经 MCP 操作**

在 Linux 上为 AI agent 创建私有的隐藏桌面（X11/Xvfb 或原生 Wayland），支持六种后端：X11、i3、KWin、GNOME、Hyprland、COSMIC。agent 通过 MCP over stdio 在该桌面内启动应用、输入、点击、截图与浏览网页，宿主机的鼠标、键盘、焦点与浏览器不受影响；用户可通过浮动查看器观察、暂停或停止。提供 npm 包、预编译二进制与 install.sh 安装脚本；GNOME 46 运行时的准备依赖 Docker，启动依赖带 overlay 支持的 bubblewrap。不用于驱动用户真实桌面，姊妹项目 computer-use-linux 承担该功能。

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

- 六种桌面后端：X11、i3、KWin、GNOME、Hyprland、COSMIC
- MCP over stdio，可接入 Claude Code、Codex 等 MCP 宿主
- 工作区私有 Wayland socket、会话总线与剪贴板，关闭后清理临时层
- workspace 内自带 Chrome 并经回环 DevTools 做浏览器自动化

## 适用场景

- agent 在不劫持本机桌面或 Chrome 会话的前提下做 GUI/网页测试
- 后台执行网页浏览或购物任务，用户可观察并随时停止
- 需要一次性干净 Linux 桌面来运行、截图并检查应用后销毁
- 长时间运行或无头 agent 需要自己的桌面

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  A hidden Linux desktop that an AI agent controls over MCP. Your mouse, keyboard, focus and browser stay yours.
> L30: Agents that "use a computer" usually take over *your* screen. They move your mouse, steal focus and drive your logg
> L66: **3. Register the MCP server.** Run `command -v agent-workspace-linux` and use its absolute path as `command` in yo

## 星数曲线

```mermaid
xychart-beta
    title "agent-sh/agent-workspace-linux 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 226 --> 259
    line [228, 229, 230, 232, 234, 235, 236, 237, 238, 240, 241, 242, 243, 247, 249, 254, 256, 257]
```

2026-11-21 228 → 2026-12-20 257（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a0175ad0dfce` · [字段定义](../../DATASET.md)*
