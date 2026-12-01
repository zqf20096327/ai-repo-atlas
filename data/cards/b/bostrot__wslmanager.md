# bostrot/wslmanager

⭐ 4,077 · Dart · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/bostrot/wslmanager) · [官网](https://wslmanager.com) · 个人维护

**给 WSL/macOS VM 用户的图形化管理器：免命令行安装备份配置发行版**

基于 Flutter 的开源 GUI，管理 Windows Subsystem for Linux 发行版，在 macOS 上通过 Apple Virtualization 框架管理原生 Linux/macOS 虚拟机。提供发行版安装（内置目录或自定义 rootfs）、复制/重命名/迁移/备份恢复、.wslconfig 图形编辑、磁盘挂载、SSH 远程管理、Docker 镜像转发行版等。Pro 付费层提供带工具调用的 AI 助手、MCP 服务器（供 Claude Desktop/Claude Code 等接入）、沙箱化 AI 执行、Web 仪表盘；AI 运行依赖用户自备 OpenAI 兼容 API key，本产品不托管任何 AI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需记忆 wsl.exe 参数即可安装、备份、迁移和删除发行版
- 可将任意 Docker Hub 镜像直接转为 WSL 发行版，无需 Docker
- MCP 服务器将 WSL 生命周期操作暴露给外部 AI 客户端
- macOS 上通过 Apple Virtualization 框架管理原生 VM（beta）

## 适用场景

- 图形化管理多个 WSL 发行版的安装、备份与迁移
- 让 Claude Desktop 等 MCP 客户端直接操作 WSL 环境
- 在同一备份目录集中管理实例并在其他电脑恢复
- 在 macOS 上用同一应用创建和管理 Linux/macOS 虚拟机

## 场景标签

 · 领域:开发者工具/虚拟化

## 证据(README 行号)

> L26: > **WSL Distro Manager** is a free, open source GUI for the Windows Subsystem
> L91: - [x] **AI assistant with tools** — the built-in chat can actually *operate* your WSL: it lists and inspects distro
> L95: - [x] **MCP server** — expose WSL to Claude Desktop, Claude Code, opencode and other MCP clients

## 星数曲线

```mermaid
xychart-beta
    title "bostrot/wslmanager 星数(近 24 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 4028 --> 4081
    line [4041, 4044, 4046, 4047, 4032, 4056, 4058, 4059, 4060, 4058, 4061, 4064, 4065, 4067, 4066, 4067, 4069, 4071, 4073, 4074, 4075, 4076, 4077, 4077]
```

2026-10-29 4,041 → 2026-12-01 4,077（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `838f80dee603` · [字段定义](../../DATASET.md)*
