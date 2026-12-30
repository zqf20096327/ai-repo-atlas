# getan/golder

⭐ 170 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 个人维护 · 中文 README

**Go 语言开源 AI 编码 agent：桌面 GUI、终端工作区与 Android 应用**

Golder 是用 Go 编写的开源 AI 编码 agent，内置文件编辑、shell、会话、provider 管理、审批与操作系统级沙箱等标准能力。提供三类形态：原生桌面 GUI（项目/会话导航、流式对话、diff 卡片、浏览器面板与桌面计算机操作）、终端工作区（agent、shell 与浏览器并排，支持 /swarm 多 agent 协作）以及基于 Kotlin/Compose + JNI 的原生 Android 应用。支持多 provider 配置、扩展与插件生态，macOS/Linux 可脚本或 Homebrew 安装，Windows 提供安装包，也可用 Go 1.27+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端工作区内 agent、shell、浏览器并排，支持 /swarm 会话级多 worker 协作与结果评审
- 原生桌面 GUI 含 diff 卡片、审批流与 Desktop Computer Use；另有 JNI 内嵌 Go Agent 的 Android 应用
- /extensions 统一管理 CLI 工具、MCP 服务、RPC 插件与 Skills，附 Feishu/Word 等官方插件与 golder-extras 第三方应用
- 支持审批、路径授权与沙箱（Linux 用 bubblewrap，macOS 用 sandbox-exec）及凭证脱敏

## 适用场景

- 在终端或桌面中让 agent 代理完成编码、调试与代码评审任务
- 在手机上通过 Android 应用运行 agent 并构建/安装 APK
- 通过 Swarm 将独立子任务委派给多个 worker 并审查其变更

## 场景标签

`编码 Agent` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together:
> L96: - **Native desktop workspace, not a terminal wrapper.** Golder GUI brings projects, sessions, streamed conversation

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 16 --> 185
    line [30, 31, 32, 33, 34, 35, 141, 146, 148, 149, 168, 171, 170]
```

2026-12-01 30 → 2026-12-30 170（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f0708693cc0b` · [字段定义](../../DATASET.md)*
