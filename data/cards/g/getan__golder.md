# getan/golder

⭐ 168 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 组织维护 · 中文 README

**Go 编写的开源 AI 编码 agent，桌面 GUI + 终端工作区 + Android 应用**

用 Go 实现的 AI 编码 agent，提供三种形态：原生桌面 GUI（项目/会话导航、流式对话、diff 卡片、审批）、终端工作区（agent、shell、浏览器三面板并列，支持分离守护进程与命名会话）和通过 JNI 运行同一 Go agent 的 Kotlin/Compose 原生 Android 应用。内置文件编辑、shell、会话、审批、OS 沙箱与凭证脱敏；/swarm 支持会话内多 worker 协作，协调者自动评审结果。通过 OpenCode Go 网关或 DashScope 等配置模型 key 使用。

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

- 终端工作区中 agent、shell、浏览器三面板并列，会话可分离后台运行
- /swarm 会话内多 worker 委派协作，协调者自动评审并记录结论
- 原生 Android 应用经 JNI 在进程内运行同一 Go agent，含 Keystore 凭证与 Install APK 操作
- /extensions 统一管理 CLI 工具、MCP 服务、RPC 插件与 Skills，走同一审批门

## 适用场景

- 在终端里以多面板方式同时跑 agent、后端 shell 和浏览器调试
- 把任务拆分给多个 worker 并行处理并集中审批结果
- 在 Android 手机上运行编码 agent 并构建/安装 APK

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together:
> L96: - **Native desktop workspace, not a terminal wrapper.** Golder GUI brings projects, sessions, streamed conversation
> L176: - `/provider` switches gateway, `/provider default <name>` sets it for new sessions, `/model` picks model and reas

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 181
    line [30, 31, 32, 33, 34, 35, 141, 146, 148, 149, 168]
```

2026-11-27 30 → 2026-12-26 168（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e53f146e925a` · [字段定义](../../DATASET.md)*
