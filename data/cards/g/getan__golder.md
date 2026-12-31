# getan/golder

⭐ 170 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 组织维护 · 中文 README

**给开发者用的开源 Go 编码 agent：GUI/终端/Android 三形态**

用 Go 实现的编码 agent，桌面原生 GUI、终端工作区（agent+shell+browser 分栏）与 Android 应用（JNI 内嵌同一 Agent）三种形态；内置文件编辑、shell、会话、审批、OS 沙箱与凭据脱敏，会话内 Swarm 可将独立子任务委派给 worker 并由协调者复核。通过网关或任意 OpenAI 兼容端点接入模型，依赖 ripgrep/bubblewrap/Git 等外部工具；macOS GUI 不再提供 Intel 版本，无监理人 Windows 下安装脚本不可用。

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

- 终端工作区将 agent、shell 与浏览器并列运行，支持命名会话与后台 daemon
- 会话内 Swarm 委派：协调者对 worker 结果自行复核并记录裁决
- 原生 Android 应用经 JNI 运行同一 Go Agent，含 Keystore 凭据与 APK 构建安装
- 扩展系统统一管理 CLI 工具、MCP 服务、RPC 插件与 Skills，过同一审批门

## 适用场景

- 在终端里让 agent 与后端 shell、浏览器协作完成编码任务
- 把独立子任务拆给多个 worker 并逐个复核其改动
- 在 Android 手机上运行编码 agent 并构建/安装 APK
- 通过飞书/Lark MCP 助手处理文档与项目需求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together: 
> L79: - **Native desktop workspace, not a terminal wrapper.** Golder GUI brings projects, sessions, streamed conversation
> L82: - **Swarm in the current session.** Open `/swarm` in the terminal UI and ask the current agent to delegate independ

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 185
    line [30, 31, 32, 33, 34, 35, 141, 146, 148, 149, 168, 171, 170, 170]
```

2026-12-02 30 → 2026-12-31 170（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `005f250adeb0` · [字段定义](../../DATASET.md)*
