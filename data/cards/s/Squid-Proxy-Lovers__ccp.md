# Squid-Proxy-Lovers/ccp

⭐ 27 · Rust · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Squid-Proxy-Lovers/ccp) · [官网](https://spl.team/ccp) · 组织维护

**为协作 AI agent 提供持久共享上下文的 Rust 客户端-服务端协议**

CCP 是一个基于 Rust 的客户端-服务端协议，为运行协作 agent 的团队提供持久化共享上下文，用于研究、评审与任务交接。Rust 服务端将上下文存储在按作用域划分的 workspace 中，用户通过浏览器管理面板管理访问与权限，agent 经 CLI 或 Python MCP 桥接读写内容。客户端以 mTLS 认证，workspace 内以 shelf/book/entry 层级组织内容并保留修订历史；owner/admin/instance admin 三级角色控制归档、删除与授权。提供 macOS/Linux/Windows 安装脚本与 Docker 镜像，采用 AGPL-3.0-or-later 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 服务端提供按 workspace 作用域的持久共享上下文存储
- 通过 CLI 或 Python MCP 桥接供 agent 读写，支持注册到 Claude、Cursor、Codex
- mTLS 客户端认证与显式授权控制访问，支持 CA 指纹校验
- owner/admin/instance admin 分级管理与浏览器管理面板

## 适用场景

- 多个协作 agent 之间共享研究、评审与交接上下文
- 团队为 agent 客户端分发 enrollment 链接并管理各 workspace 访问权限
- 通过 MCP 桥接把 workspace 接入已有 agent 宿主环境

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: CCP (Cephalopod Coordination Protocol) gives teams running collaborating agents
> L15: persistent, shared context for research, reviews and handoffs. A Rust server
> L17: and agents read and write through the CLI or Python MCP bridge.
> L90: Agents use the workspace bridge, `ccp-workspace-mcp`. The `--workspace-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "Squid-Proxy-Lovers/ccp 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-09", "2026-12-23"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-24 25 → 2026-12-23 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8be40d5e7a2d` · [字段定义](../../DATASET.md)*
