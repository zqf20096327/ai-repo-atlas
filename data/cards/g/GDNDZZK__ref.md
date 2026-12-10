# GDNDZZK/ref

⭐ 5 · Rust · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/GDNDZZK/ref) · 个人维护 · 中文 README

**给开发者的多会话 Rust 编码代理：服务端与终端/桌面/网页三端界面解耦**

以 Rust 编写的编码代理：ref-server 在后台运行会话、agent 循环、LLM 调用、工具与权限，终端 TUI、Qt 桌面 GUI 与浏览器 Web UI 三端只作展示，可在切换后端连接的同时保持会话运行。支持多会话并排分屏、会话间互发消息、build agent 派发子任务，编辑基于带哈希标记的行号以检测过期视图。提供预编译二进制与源码构建两种安装方式，GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端与三端界面解耦，会话在窗口关闭后继续运行
- 分屏并排管理多个后台会话，会话间可互发消息
- 基于哈希标记行号的文件编辑，检测过期文件视图
- MCP 服务器支持 stdio 与 Streamable HTTP

## 适用场景

- 在终端、桌面和浏览器之间切换继续同一个编码会话
- 同时运行多个代理会话并排观察进度
- 对工具调用设置允许/询问/拒绝的权限模式

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A coding agent written in Rust, for the terminal, the desktop and the browser.**
> L21: - **Server and interfaces are separate.** `ref-server` runs sessions, the agent loop, LLM calls, tools and permissi

## 星数曲线

```mermaid
xychart-beta
    title "GDNDZZK/ref 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-04 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `55796a86d862` · [字段定义](../../DATASET.md)*
