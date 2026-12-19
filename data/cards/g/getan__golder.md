# getan/golder

⭐ 35 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 组织维护 · 中文 README

**面向开发者的开源 Go 语言桌面与终端 AI 编码 agent**

用 Go 编写的 AI 编码 agent，提供三种形态：终端工作区（`golder workspace`，agent、shell 与浏览器同屏）、原生桌面 GUI（项目/会话导航、流式对话、diff 卡片、审批与浏览面板）和 Android 原生应用（Kotlin/Compose 经 JNI 进程内运行同一 Go agent）。内置文件编辑、shell、会话、provider 配置、审批与 OS 沙箱、凭据脱敏等能力；Manager 模式可管理多个 worker 会话并实施每仓库单一写租约。支持通过 `/extensions` 接入 MCP 服务、RPC 插件与 Skills，并提供飞书/Lark、Word 文档等第一方助手及 `golder-extras` 第三方应用仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent+shell+浏览器三面板终端工作区，支持命名会话与守护进程分离
- Manager 模式审查 worker 证据、分配任务并强制每仓库一个写租约
- 原生桌面 GUI 与 Android 应用（JNI 进程内运行同一 Go agent）
- 扩展机制统一管理 CLI 工具、MCP 服务、RPC 插件与 Skills，过同一审批门

## 适用场景

- 在终端工作区让 agent、shell 与浏览器并排协作完成编码任务
- 用 Manager 模式拆分任务给多个 worker 并跟踪进度与写租约
- 在 Android 手机上运行 agent 完成构建 APK 并安装
- 接入 MCP 服务与插件生态扩展 agent 能力

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together: 
> L94: - **Terminal workspace with agent, shell and browser in one panel.** `golder workspace` keeps the agent, a shell an
> L200: - `/provider` switches gateway, `/provider default <name>` sets it for new sessions, `/model` picks model and reas

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19"]
    y-axis "stars" 27 --> 36
    line [28, 29, 30, 31, 32, 33, 34, 35]
```

2026-11-20 28 → 2026-12-19 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8b3581b0408e` · [字段定义](../../DATASET.md)*
