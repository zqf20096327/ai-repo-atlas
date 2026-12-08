# bostrot/wslmanager

⭐ 4,092 · Dart · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/bostrot/wslmanager) · [官网](https://wslmanager.com) · 个人维护 · 中文 README

**WSL 发行版管理 GUI，附 AI 助手与 MCP 服务器**

基于 Flutter 的图形界面，用于安装、复制、重命名、迁移、备份和删除 WSL 发行版，无需记忆 wsl.exe 参数；支持从内置目录或自备 rootfs 安装、Docker 镜像转为实例、磁盘压缩与挂载、.wslconfig 编辑、SSH 远程管理，并在 macOS 上通过 Apple Virtualization 框架管理本地 VM。Pro 付费层提供带工具调用的 AI 助手、MCP 服务器（供 Claude Desktop/Claude Code 等客户端操作 WSL）、AI Workspace 沙箱与 Web 面板；AI 使用用户自带的 OpenAI 兼容 API key，产品本身不托管 AI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 安装、备份、迁移与删除 WSL 发行版及 VM，无需 CLI 参数
- AI 助手通过工具直接操作 WSL 实例（Pro）
- MCP 服务器将 WSL 暴露给 Claude Desktop、Claude Code、opencode 等客户端（Pro）
- 可将任意 Docker 镜像转为发行版实例，Docker 本身非必需

## 适用场景

- 在 GUI 里安装、备份与迁移 WSL 发行版
- 让 AI 助手代为执行安装发行版、改配置、挂盘等操作
- 通过 MCP 让外部 AI 客户端管理 WSL 环境
- 在 macOS 上以同一应用管理 Linux/macOS 虚拟机

## 场景标签

 · 领域:开发者工具/系统管理

## 证据(README 行号)

> L26: > **WSL Distro Manager** is a free, open source GUI for the Windows Subsystem
> L30: > editing, remote WSL over SSH, and an MCP server that lets AI agents drive
> L91: - [x] **AI assistant with tools** — the built-in chat can actually *operate* your WSL: it lists and inspects distro

## 星数曲线

```mermaid
xychart-beta
    title "bostrot/wslmanager 星数(近 24 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4053 --> 4092
    line [4056, 4058, 4059, 4060, 4058, 4061, 4064, 4065, 4067, 4066, 4067, 4069, 4071, 4073, 4074, 4075, 4076, 4077, 4080, 4083, 4085, 4086, 4089, 4089]
```

2026-11-08 4,056 → 2026-12-08 4,089（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `299440e5171c` · [字段定义](../../DATASET.md)*
