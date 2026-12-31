# RegiByte/the-tower

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RegiByte/the-tower) · 个人维护

**本地优先的多编码 Agent 会话统一管理平台**

在本地机器上运行的编码 Agent 管理平台，把 Claude Code、Codex 与 opencode 汇聚到浏览器界面中。每个 Agent 作为 worker 拥有独立终端与默认独立的 Git checkout，会话、消息与文件在单个会话结束后保留。以 project 为 floor 组织，worker 可通过 tower hire 组建 crew，支持消息频道、diff 审查、Markdown/HTML 导出、扩展系统（extension.json 清单 + Git 仓库形式注册表）与多渲染器界面（含手机版与 3D 界面）。安装依赖 Node.js 24.12+、Git 2.38+、Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理 Claude Code、Codex、opencode 三种运行时的 Agent 会话
- worker 具备持久化终端（PTY）、跨会话保留的对话与文件
- tower hire 支持组建多 Agent crew 与协调者机制
- 可扩展架构：extension.json 清单、Git 注册表共享、自定义渲染器读取同一 board

## 适用场景

- 在同一界面管理多个项目里的编码 Agent 会话
- 让多个 Agent 组队协作完成修复任务并互相审查 diff
- 在手机或其他界面（3D/自建渲染器）查看并操作 Agent 队列

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: The tower is a local-first platform for working with coding agents across your projects. It runs on your
> L4: machine and brings Claude Code, Codex and opencode together in your browser. Each agent is a **worker** with

## 星数曲线

```mermaid
xychart-beta
    title "RegiByte/the-tower 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5154f294867a` · [字段定义](../../DATASET.md)*
