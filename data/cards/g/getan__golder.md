# getan/golder

⭐ 146 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 个人维护 · 中文 README

**面向桌面与终端的 Go 语言开源 AI 编码 agent**

以 Go 编写的编码 agent，内置文件编辑、shell、会话、providers、审批与 OS 沙箱等标准能力。提供原生桌面 GUI（项目/会话导航、流式对话、diff 卡片）、agent+shell+浏览器并排的终端工作区、原生 Android 应用（JNI 运行同一 Go Agent），以及 Manager 模式对多个 worker 会话进行任务分配、进度跟踪与每仓库单一写租约管理。附带第一方 MCP 助手（飞书/Lark、docx）与第三方 golder-extras 应用生态。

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

- 终端工作区将 agent、shell 与浏览器并排，支持具名会话与分离守护进程
- Manager 模式管理多个 worker，强制每仓库一个写租约
- 原生 Android 应用经 JNI 运行同一 Go Agent，含 Keystore 凭据与 GitHub Actions APK 构建
- 第一方 MCP 助手（飞书/Lark、Word 文档）与 golder-extras 第三方应用生态

## 适用场景

- 在终端或桌面 GUI 中让 agent 读写代码、执行 shell 与浏览网页
- 用 Manager 模式给多个 worker 分配任务并跟踪进度
- 在 Android 手机上运行 agent 并构建/安装 APK
- 通过飞书/Lark 与 Word 文档助手处理办公内容

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together:
> L121: - **Native desktop workspace, not a terminal wrapper.** Golder GUI brings projects, sessions, streamed conversatio
> L124: - **Manager mode.** `golder manager` opens a Manager session and TUI over the workspace control plane: it reviews 

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18 --> 157
    line [29, 30, 31, 32, 33, 34, 35, 141, 146]
```

2026-11-24 29 → 2026-12-23 146（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9aed82fa5a2a` · [字段定义](../../DATASET.md)*
