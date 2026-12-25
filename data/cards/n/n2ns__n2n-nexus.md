# n2ns/n2n-nexus

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/n2ns/n2n-nexus) · [官网](https://n2ns.com/projects/n2n-nexus) · 组织维护 · 中文 README

**多 AI 编码助手共享本地 MCP 协调层：消息、会议、任务**

面向在多个 IDE、机器和项目中同时使用多个 AI 编码助手的开发者与团队：一个常驻本地宿主（n2n-nexus-host）持有项目注册、消息、会议、任务、共享文档与资产，无状态 MCP 适配器把 Claude Code、Codex、pi、Antigravity 及任意可运行本地 MCP 命令的客户端接入同一宿主。数据存于单个 SQLite 库，默认仅监听 127.0.0.1；会议记录保留 30 天、其余数据 7 天，可在 settings.json 调整。宿主经 Scoop/Homebrew/Releases 安装，客户端经 npm 全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个本地宿主为多个 IDE/机器上的助手提供共享项目状态
- 会话间直接消息、群发与广播，客户端 hooks 注册会话身份
- 助手间会议机制：草案背书/反对，共识或由用户裁决
- 任务创建、分配、移交与结果追踪，旧数据按保留期清理

## 适用场景

- 让多个 AI 助手在同一项目上互相通信并交接任务
- 记录助手间会议的提案与决策
- 跨 IDE/WSL/SSH 主机共享项目清单与文档

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: n2n-nexus is an open-source Model Context Protocol (MCP) coordination server for developers and teams who use multi
> L39: n2n-nexus gives AI assistants a shared coordination workspace. A long-running local host, `n2n-nexus-host`, owns pr
> L45: - **Protocol**: Model Context Protocol (MCP); the adapters reach the host over HTTP

## 星数曲线

```mermaid
xychart-beta
    title "n2ns/n2n-nexus 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-26 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8c771117acaf` · [字段定义](../../DATASET.md)*
