# bostrot/wslmanager

⭐ 4,117 · Dart · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/bostrot/wslmanager) · [官网](https://wslmanager.com) · 个人维护

**管理 WSL 发行版的 GUI，另含 AI 助手与 MCP 服务器**

免费开源的 Windows Subsystem for Linux 图形管理工具：内置目录安装发行版、备份/复制/移动/还原实例、编辑 .wslconfig、挂载磁盘、SSH 远程管理 WSL；在 macOS 上通过 Apple Virtualization 框架管理原生 Linux/macOS 虚拟机。Pro 付费层提供带工具调用的 AI 助手、MCP 服务器（供 Claude Desktop/Claude Code 等 MCP 客户端驱动 WSL）、沙箱 AI 与 Web 仪表盘；AI 功能使用用户自备的 OpenAI 兼容 API key，不托管任何 AI 服务。自 2021 年起为个人业余项目。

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

- 免 CLI 完成 WSL 发行版的安装、备份、迁移与配置
- MCP 服务器将 WSL 全生命周期工具暴露给外部 AI 客户端
- 把任意 Docker 镜像转为发行版实例，无需安装 Docker
- macOS 上通过 Virtualization 框架管理 Linux 与 macOS 虚拟机

## 适用场景

- 用图形界面备份、迁移或还原多个 WSL 发行版
- 让 Claude Desktop 等外部 AI 客户端通过 MCP 操作 WSL 环境
- 在 Mac 上创建和管理 Linux/macOS 虚拟机
- 把配置好的发行版打包为可移植 .wsl 文件分发

## 场景标签

 · 领域:开发者工具/系统管理

## 证据(README 行号)

> L26: > **WSL Distro Manager** is a free, open source GUI for the Windows Subsystem
> L91: - [x] **AI assistant with tools** — the built-in chat can actually *operate* your WSL: it lists and inspects distro
> L106: > is free and stays free, and the whole app stays open source. Pro is the AI

## 星数曲线

```mermaid
xychart-beta
    title "bostrot/wslmanager 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4077 --> 4120
    line [4080, 4083, 4085, 4086, 4089, 4092, 4096, 4100, 4102, 4103, 4104, 4105, 4107, 4109, 4112, 4114, 4116, 4115, 4117]
```

2026-12-03 4,080 → 2027-01-01 4,117（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e53c9c6417db` · [字段定义](../../DATASET.md)*
