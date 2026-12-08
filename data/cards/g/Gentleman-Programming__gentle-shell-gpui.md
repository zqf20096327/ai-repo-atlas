# Gentleman-Programming/gentle-shell-gpui

⭐ 408 · Rust · 推送 2026-12-08 · [GitHub](https://github.com/Gentleman-Programming/gentle-shell-gpui) · [官网](https://gentle-ai.gentlemanprogramming.com/) · 个人维护

**给 AI 编码 agent 的原生 Rust+GPUI 桌面工作台**

基于 Rust 与 GPUI 构建的桌面应用，为 Gentle Shell（终端内的 AI 编码 agent）提供原生宿主窗口：每个 agent 标签通过 RPC 协议连接 `gentle-shell --mode rpc`，不重新实现 agent 本体。功能覆盖平铺窗格、内嵌终端与 PTY、文件树与 Git 操作（提交、分支图、worktree）、生成式 UI 面板、应用内浏览器与设备模拟器。依赖 Node.js、Gentle Shell 本体与 Git，首个发行版需在启动后完成环境检查安装。提供 macOS dmg、Windows 安装包、Linux tar.gz 与源码构建（Rust 1.88+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 RPC 宿主 Gentle Shell，权限、记忆、技能等能力原样运行
- 平铺窗格工作区：agent/终端/文件窗格可分屏、拖动与撤销关闭
- 生成式 UI：图表、表格、表单、看板面板，编辑结果回传 agent
- 应用内浏览器、iOS/Android 模拟器与 Maestro UI 测试集成

## 适用场景

- 在一个桌面窗口里同时管理多个 AI 编码 agent 会话
- 边看 agent 边操作文件、Git 与终端的开发工作流
- 让 agent 生成的 Web 应用直接在应用内浏览器中打开验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Gentle Shell desktop app: a native workspace for AI coding agents, with your terminals, files, Git and previews
> L56: The app does not reimplement Gentle Shell. Each agent tab starts `gentle-shell --mode rpc` and talks to it over Pi'

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-shell-gpui 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 173 --> 175
    line [174, 174]
```

2026-12-07 174 → 2026-12-08 174（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `96d4737fee25` · [字段定义](../../DATASET.md)*
