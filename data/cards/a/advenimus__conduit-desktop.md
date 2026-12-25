# advenimus/conduit-desktop

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/advenimus/conduit-desktop) · [官网](https://conduitdesktop.com) · 组织维护

**给 DevOps/运维的远程连接管理器，供 AI agent 经 MCP 驱动基础设施**

跨平台远程连接管理器，支持 SSH、RDP（FreeRDP 3.x）、VNC 与 Web 会话，内置 AES-256 加密凭据库。核心机制是内置 MCP 服务器，把连接、会话、凭据操作暴露为 60+ 个工具，Claude Code 或 Codex 等兼容客户端可通过本地 socket 调用，配合逐工具审批门、敏感参数掩码与 120 秒自动拒绝等安全控制。本体不内置模型、不代理 AI 请求；桌面客户端 Apache 2.0 开源，团队保险库为可选 Pro/Team 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，暴露 60+ 工具覆盖应用全部操作
- 支持 SSH/RDP/VNC/Web 四类协议与 AES-256 加密凭据库
- 逐工具审批、敏感参数掩码、120 秒自动拒绝等 agent 安全控制
- 桌面客户端（Electron、FreeRDP helper、MCP 服务器）以 Apache 2.0 开源

## 适用场景

- 让 Claude Code/Codex 对真实服务器执行命令、操作远程桌面
- 集中管理混合 SSH/RDP/VNC 的服务器与凭据
- 团队以零知识方式共享凭据库
- 从 Devolutions RDM 导入现有连接配置

## 场景标签

 · 领域:开发运维/远程桌面管理

## 证据(README 行号)

> L11: Conduit is a cross-platform remote connection manager for **SSH, RDP, VNC, and web sessions** with an encrypted cre
> L13: What makes it different: Conduit ships a **Model Context Protocol (MCP) server** that exposes every connection, eve
> L15: Conduit does not ship its own AI. You bring your own: **Claude Code** (Anthropic) or **Codex** (OpenAI), using your

## 星数曲线

```mermaid
xychart-beta
    title "advenimus/conduit-desktop 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 20 --> 27
    line [21, 22, 23, 24, 26, 26]
```

2026-11-26 21 → 2026-12-25 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6015b1b016b4` · [字段定义](../../DATASET.md)*
