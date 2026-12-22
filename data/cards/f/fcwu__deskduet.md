# fcwu/deskduet

⭐ 4,222 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/fcwu/deskduet) · 个人维护 · 中文 README

**浏览器中运行的 Ubuntu/Debian 桌面容器，供人与 AI agent 共用**

把 Ubuntu 或 Debian 桌面装入 Docker 容器并在浏览器中打开，通过 VNC 或 WebRTC 流传输视频与声音，用户可随时接管鼠标键盘。内置 Rust 程序 vncd 启动桌面与 VNC 服务器，并提供 HTTP API 与 MCP 端点，使 AI agent 可在同一屏幕上执行截图、鼠标、键盘、窗口与浏览器（DevTools 协议）操作。提供 xfce4/gnome/labwc 多种镜像，支持用户/密码配置、活动记录、反向代理与子路径部署。旧版镜像已停止更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 与 HTTP API 提供 agent 操作端点：截图、鼠标、键盘、窗口、浏览器
- Wayland 桌面通过 WebRTC 流传输 H.264 视频与 Opus 声音，无需宿主机声设备
- MODE=agent 模式：agent 输入标注、可录制活动日志、顶部状态栏
- 支持 CJK 输入法透传、双向剪贴板、拖放文件进容器

## 适用场景

- 让 Claude 等 agent 在真实桌面上操作 Chromium 完成任务，同时旁观其点击
- 远程在浏览器里使用带声音的 Linux 桌面
- 给 agent 搭建可观察、可录制的 computer-use 测试环境

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Your AI agent works on the same desktop at the same time, through MCP or an HTTP API: screenshots, mouse, keyboard,
> L64: - **Agent API and MCP**: screenshots, mouse, keyboard, windows and the browser; see Agent API and MCP.
> L189: AI agents can take screenshots, click, type and list windows over HTTP or MCP, with no VNC client and no `xdotool`

## 星数曲线

```mermaid
xychart-beta
    title "fcwu/deskduet 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 4216 --> 4223
    line [4217, 4218, 4217, 4219, 4220, 4221, 4222, 4222]
```

2026-12-12 4,217 → 2026-12-22 4,222（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `8f682717ff0b` · [字段定义](../../DATASET.md)*
