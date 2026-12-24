# getan/golder

⭐ 148 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 个人维护 · 中文 README

**给开发者的开源 Go 编码 agent，覆盖桌面、终端与 Android**

Go 编写的开源 AI 编码 agent，提供三种形态：原生桌面 GUI、终端工作区（agent+shell+浏览器分 pane）、通过 JNI 运行同一 Go agent 的原生 Android 应用。内置文件编辑、shell、会话、审批门、OS 沙箱与凭据脱敏；Manager 模式可管理多个 worker 并按仓库施加单一写租约。插件生态含飞书/Lark、Word 等官方 MCP 助手与第三方应用。CLI 安装脚本需要 curl，Windows 不支持该脚本。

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

- 终端工作区将 agent、shell、浏览器置于同一分 pane 界面，支持命名会话与分离 daemon
- Manager 模式审查 worker 产出、分配任务并强制每仓库单一写租约
- 原生 Android 应用经 JNI 进程内运行 Go agent，含 Keystore 凭据与 GitHub Actions APK 构建
- /extensions 统一管理 CLI 工具、MCP 服务、RPC 插件与 Skills，均经审批门

## 适用场景

- 在终端或桌面以 agent 方式修改代码、运行测试、查看 diff
- 用 Manager 模式协调多个 agent worker 并行处理任务
- 在 Android 手机上运行编码 agent 并构建/安装 APK

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together:
> L121: - **Native desktop workspace, not a terminal wrapper.** Golder GUI brings projects, sessions, streamed conversatio
> L124: - **Manager mode.** `golder manager` opens a Manager session and TUI over the workspace control plane: it reviews 

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 159
    line [29, 30, 31, 32, 33, 34, 35, 141, 146, 148]
```

2026-11-25 29 → 2026-12-24 148（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `31013f18e6df` · [字段定义](../../DATASET.md)*
