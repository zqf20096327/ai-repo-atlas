# bostrot/wslmanager

⭐ 4,117 · Dart · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/bostrot/wslmanager) · [官网](https://wslmanager.com) · 个人维护

**无需记 wsl 命令即可安装/备份/迁移 WSL 发行版的 GUI**

基于 Flutter 的开源 GUI，用于管理 Windows 上的 WSL 发行版及 macOS 上的原生虚拟机（Apple Virtualization framework，beta）。支持从内置目录或 rootfs 安装、复制/重命名/迁移/备份/还原实例、压缩虚拟磁盘、将 Docker 镜像转为发行版、编辑 .wslconfig、SSH 远程管理、磁盘挂载、多语言界面。Windows 提供 Arm64 安装包与便携包；AI 助手、MCP 服务器、Web 面板等属一次性付费的 Pro 层，AI 凭用户自带的 OpenAI 兼容 API key 运行，不托管任何 AI 服务。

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

- 安装/复制/迁移/备份/删除发行版与压缩虚拟磁盘
- 可用任意 Docker 镜像创建发行版，无需安装 Docker
- 内置 AI 助手与 MCP 服务器（Pro），工具调用可操作 WSL
- macOS 上通过 Apple Virtualization framework 管理 Linux/macOS 虚拟机

## 适用场景

- 不用命令行安装、备份和迁移 WSL 发行版
- 让 AI agent 通过 MCP 调用工具操作 WSL 环境
- 在 Mac 上以 GUI 创建和管理 Linux/macOS 虚拟机
- 用沙箱发行版隔离运行 AI 工具

## 场景标签

 · 领域:开发工具/系统管理

## 证据(README 行号)

> L27: > **WSL Distro Manager** is a free, open source GUI for the Windows Subsystem
> L92: - [x] **AI assistant with tools** — the built-in chat can actually *operate* your WSL: it lists and inspects distro
> L112: ## 🤖 AI assistant & MCP *(Pro)*

## 星数曲线

```mermaid
xychart-beta
    title "bostrot/wslmanager 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4080 --> 4120
    line [4083, 4085, 4086, 4089, 4092, 4096, 4100, 4102, 4103, 4104, 4105, 4107, 4109, 4112, 4114, 4116, 4115, 4117, 4117]
```

2026-12-04 4,083 → 2027-01-02 4,117（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `21898a425731` · [字段定义](../../DATASET.md)*
