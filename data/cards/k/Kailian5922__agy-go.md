# Kailian5922/agy-go

⭐ 19 · Dart · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Kailian5922/agy-go) · 个人维护 · 中文 README

**免 Root 的 Android 端 Antigravity CLI 客户端与本机运行时**

为 Google Antigravity CLI（agy）提供的非官方 Android 免 Root 客户端与本机运行时：通过 Appine Debian 13、原生 Bionic、PRoot Ubuntu 三种用户态引擎运行未修改的官方 agy 二进制，无需 Root 或 Termux。功能覆盖官方 136 插件商店与 OAuth 2.1 认证、SAF + Host-FUSE 文件直挂、SSH 远程遥控与多标签终端、15 项 Shizuku 虚拟屏手机操控 MCP 工具、后台保活，以及像素桌宠、图表卡片、中英双语等套件。提供 GitHub Releases 的 arm64 APK 安装包，源码可用 Flutter/NDK 构建，以 AGPL-3.0 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三态本机引擎（Appine Debian 13 / 原生 Bionic / PRoot Ubuntu），免 Root 免 Termux
- 同步官方 136 款插件商店，内置 MCP OAuth 2.1 与 Google OAuth / GEMINI_API_KEY 双认证
- SAF + Host-FUSE 零拷贝直挂工作区，DocumentsProvider 与系统文件 App 互通
- Shizuku 虚拟屏 MCP 手机操控（触控接管、脚本录制回放）与后台防冻结保活

## 适用场景

- 在 Android 手机上运行 Antigravity CLI 进行 agent 编码任务
- 通过 SSH 或 Web Remote Control 远程遥控远端 agy 会话
- 让 agent 通过 MCP 工具操控手机（预览、触控、脚本回放）
- 在免 Root 设备上使用完整 Linux 工具链（PRoot Ubuntu rootfs）

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: > **English:** Unofficial open-source Android client & on-device runtime for the unmodified Google Antigravity CLI 
> L50: - **三态本机引擎（免 Root / 免 Termux）**：默认 **Appine Debian 13**（用户态 Linux 内核、零 `ptrace`、真 PTY），支持与 **原生 Bionic**、**PRoot Ub
> L72: - **遵循 Antigravity 服务条款第 6 条**：仅运行**未修改**的 Google 官方 `agy` 二进制，全部交互经由官方公开接口（ACP / 无头 CLI / Remote Control / 标准扩展）；不

## 星数曲线

```mermaid
xychart-beta
    title "Kailian5922/agy-go 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 5, 6, 9, 12, 14, 15, 16, 17, 19, 19]
```

2026-12-12 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `bf0b97cf93bd` · [字段定义](../../DATASET.md)*
