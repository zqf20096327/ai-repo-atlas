# devsy-org/devsy

⭐ 158 · Go · MPL-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/devsy-org/devsy) · [官网](https://devsy.sh) · 组织维护

**为团队和 AI 编码代理提供标准化隔离工作区**

Devsy 提供桌面应用与命令行工具，从统一的 devcontainer.json 定义构建可移植工作区，运行于本地 Docker、Kubernetes、云服务商及 SSH 远程主机。核心机制包括：每个 AI 编码代理在独立容器中运行、Git 与 Docker 凭据同步进工作区、空闲工作区自动关停、预构建支持。支持 VS Code 与 JetBrains，提供从 DevPod 迁移的文档；安装步骤见官网文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于开放 DevContainer 标准，工作区跨 provider 后端可移植
- 每个 AI 编码代理在独立容器中运行，可销毁重建
- 提供 macOS/Windows/Linux 桌面应用与多平台 CLI
- 空闲工作区自动关停与预构建、凭据同步

## 适用场景

- 为团队和 AI 编码代理提供隔离的开发工作区
- 同一环境定义在本地与远程/云端运行
- 需要大量 agent 容器时用 Kubernetes 或云服务商扩容

## 场景标签

 · 领域:开发工具/开发环境管理

## 证据(README 行号)

> L7: Devsy gives teams and their AI coding agents separate workspaces built from one standard definition. Workspaces run 
> L122:  Containers for agents
> L138:  Choose where agents run

## 星数曲线

```mermaid
xychart-beta
    title "devsy-org/devsy 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 139 --> 159
    line [140, 142, 144, 146, 147, 150, 151, 153, 154, 155, 156, 157, 158, 158]
```

2026-11-23 140 → 2026-12-22 158（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `37309101b691` · [字段定义](../../DATASET.md)*
