# fcwu/deskduet

⭐ 4,221 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fcwu/deskduet) · 个人维护 · 中文 README

**浏览器里的 Ubuntu/Debian 桌面容器，AI agent 与人共用同一屏幕**

把 Ubuntu 或 Debian 桌面放进 Docker 容器，通过浏览器访问：Wayland 桌面经 WebRTC 推视频与声音，VNC 通道承载键鼠输入，用户可随时接管鼠标。AI agent 通过 MCP 或 HTTP API 在同一桌面操作——截图、鼠标、键盘、窗口与经 DevTools 协议的浏览器控制；提供 MODE=agent 模式、操作前截图一致性检查（OBSERVATION_CHECK）、按工具的审批列表（APPROVAL_REQUIRED）与 agent 输入录制/活动日志。支持多语言输入法、剪贴板双向同步、反向代理与子路径部署。核心是一个 Rust 程序 vncd 作为入口。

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

- Agent 经 MCP 或 HTTP API 操作同一桌面：截图、鼠标、键盘、窗口与浏览器（DevTools）
- OBSERVATION_CHECK 拒绝针对过期截图的输入，APPROVAL_REQUIRED 支持按工具人工审批
- Wayland 桌面（labwc/gnome 26.04）经 WebRTC 输出 H.264 视频与 Opus 声音
- agent 输入录制、活动日志与顶栏可见化，用户随时接管

## 适用场景

- 给 computer-use agent 提供可观察、可接管的桌面运行环境
- 远程在浏览器中使用带声音的 Linux 桌面
- 在隔离容器中让 agent 操作浏览器完成网页任务

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: DeskDuet puts an Ubuntu or Debian desktop in a Docker container and opens it in your browser. Look in whenever you l
> L11: Your AI agent works on the same desktop at the same time, through MCP or an HTTP API: screenshots, mouse, keyboard,
> L64: - **Agent API and MCP**: screenshots, mouse, keyboard, windows and the browser; see Agent API and MCP.

## 星数曲线

```mermaid
xychart-beta
    title "fcwu/deskduet 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4216 --> 4223
    line [4217, 4218, 4217, 4219, 4220, 4221, 4222, 4221, 4221]
```

2026-12-12 4,217 → 2026-12-26 4,221（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5b92151d3c58` · [字段定义](../../DATASET.md)*
