# bytesbay/pi-gpui

⭐ 321 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bytesbay/pi-gpui) · [官网](https://pi-gpui.dev) · 组织维护 · 中文 README

**pi 编程 agent 的原生 GUI 客户端，Rust+GPUI 构建**

用 Rust 与 Zed 的 UI 框架 GPUI 编写的 pi coding agent 图形界面，不依赖 Electron 或 webview，通过 RPC 运行用户已安装的 pi，复用其模型、扩展、技能与会话。支持 macOS/Linux/Windows，提供会话侧栏、分屏标签、内置终端、文件浏览与 git 变更面板、子 agent 任务管理、ssh 远程 pi、插件系统与自更新。安装包约 25 MB，启动约 0.4 s。需要本机已装 pi 1.4+；Windows 与 Intel mac 版为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 GPUI 界面，通过 RPC 运行已有的 pi 及其模型/扩展/技能/会话
- 多项目多会话侧栏、分屏标签、内置终端与文件/变更面板
- 支持 ssh 远程运行 pi、任意语言插件、会话树与跨会话搜索
- 应用内登录模型 provider、上下文用量与 token 速率展示

## 适用场景

- 在桌面 GUI 中管理多个 pi 编程会话而不中断后台工作
- 把终端里开始的 pi 会话迁移到图形界面继续
- 通过 ssh 在服务器上运行 pi 并在本地查看与交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A native GUI for the pi coding agent, written in Rust with GPUI, the UI framework behind Zed. No Electron, no webvie
> L46: Needs pi 1.4 or newer within pi 1.x. The app finds pi in `PI_EXECUTABLE`, `PATH` or your login shell (so nvm instal

## 星数曲线

```mermaid
xychart-beta
    title "bytesbay/pi-gpui 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 214 --> 331
    line [223, 227, 229, 232, 234, 237, 244, 248, 251, 254, 262, 268, 282, 283, 284, 285, 290, 295, 299, 303, 306, 309, 316, 322, 322]
```

2026-12-04 223 → 2027-01-02 322（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f7ad568bb623` · [字段定义](../../DATASET.md)*
