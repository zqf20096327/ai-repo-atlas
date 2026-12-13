# fcwu/deskduet

⭐ 4,217 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/fcwu/deskduet) · 个人维护 · 中文 README

**容器化 Ubuntu/Debian 桌面，供人和 AI agent 同屏操作**

把 Ubuntu 或 Debian 桌面（Xfce/GNOME/labwc）放进 Docker 容器，通过浏览器访问，Wayland 版经 WebRTC 传输视频与声音，用户可随时接管鼠标键盘。AI 部分：内置 Agent API 与 MCP 服务器，提供截图、鼠标、键盘、窗口列表及 DevTools 协议浏览器控制等工具，Claude Code 可直接以 MCP 方式接入。支持密码保护、反向代理与子路径部署、CJK 输入、剪贴板同步、supervisor 托管额外程序。旧名 docker-ubuntu-vnc-desktop，6.x 后镜像不再更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 screenshot/click/drag/key/type 等 8 个桌面操作工具
- Wayland 版以 H.264+Opus 经 WebRTC 传输画面与声音，无需宿主机声卡
- 同一屏幕人与 agent 共用，所有操作在浏览器中可见
- 提供 xfce4/gnome/labwc 多种镜像，最低闲置内存约 80 MiB

## 适用场景

- 让 Claude 等 agent 在真实桌面里执行浏览器操作并汇报结果
- 远程通过浏览器访问带声音的 Linux 桌面
- 给 agent 搭建可观察、可随时接管的计算机操作环境

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11: Your AI agent works on the same desktop at the same time, through MCP or an HTTP API: screenshots, mouse, keyboard,
> L62: - **Agent API and MCP**: screenshots, mouse, keyboard, windows and the browser; see Agent API and MCP.
> L90: |`AGENT_API`|`true`|`false` turns off the screenshot, input, MCP and browser endpoints for AI agents; see Agent API

## 星数曲线

```mermaid
xychart-beta
    title "fcwu/deskduet 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 4216 --> 4218
    line [4217, 4217]
```

2026-12-12 4,217 → 2026-12-13 4,217（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `14d14d2ab7ed` · [字段定义](../../DATASET.md)*
