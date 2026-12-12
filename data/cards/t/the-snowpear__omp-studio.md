# the-snowpear/omp-studio

⭐ 322 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/the-snowpear/omp-studio) · [官网](https://the-snowpear.github.io/omp-studio/) · 组织维护 · 中文 README

**oh-my-pi 编码代理的跨平台桌面 GUI 工作台**

基于 Electron 与 React 构建的桌面应用，为 oh-my-pi（omp）AI Coding Agent 提供图形界面与可摆放工作台：多会话并行对话、审批、子 Agent、Git/Worktree、文件、终端、托管浏览器、Computer Use、MCP/Skills 与模型配置集成于同一窗口，通过类型化 Studio Bridge 直接调用 Runtime，不解析 TUI 文本或模拟按键。支持窗口拖拽、吸附分屏、独立置顶与布局恢复，另提供无需桌面程序的独立 Web 工作台。模型与登录沿用 OMP 自身配置，本仓库不内置供应商密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 类型化 Studio Bridge 直接对接 Runtime，不解析 TUI/ANSI 输出
- 窗口可拖拽浮动、吸附分屏、钉成独立系统窗口，布局重启后恢复
- 集成 Git/终端/浏览器/Computer Use/SSH/WSL2/MCP 等本机能力
- 提供独立 Web 工作台，支持局域网 HTTPS 配对与设备授权管理

## 适用场景

- 以图形界面并行管理多场编码代理会话与子 Agent
- 在工作台内完成代码审查、diff、提交与 Worktree 操作
- 通过局域网在手机或平板上接管本机代理会话
- 为远程项目通过 SSH 工作区运行代理与 Git 操作

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L26: **OMP Studio** 是 oh-my-pi（`omp`）AI Coding Agent 的跨平台桌面 GUI 与可视化工作台（支持 Windows、macOS 与 Linux）。它基于 Electron 与 React，将
> L326: OMP Studio 是 omp 的桌面外壳。模型、登录、Skills 和会话都沿用 OMP 自己的配置与格式；Studio 通过 Bridge 调用 Runtime 的语义能力，不包装终端。上游 OMP 的缺陷请提交到 can

## 星数曲线

```mermaid
xychart-beta
    title "the-snowpear/omp-studio 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 211 --> 332
    line [221, 229, 238, 247, 251, 255, 258, 261, 269, 277, 285, 290, 291, 298, 316, 322]
```

2026-11-23 221 → 2026-12-12 322（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `65cf38e67b66` · [字段定义](../../DATASET.md)*
