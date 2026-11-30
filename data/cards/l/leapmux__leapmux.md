# leapmux/leapmux

⭐ 124 · Go · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/leapmux/leapmux) · [官网](https://leapmux.dev) · 组织维护

**多 AI 编码 agent 的一体化多路复用工作区**

以单一 Go 二进制为核心的多 agent 编排工作台：在浏览器或 Tauri 桌面端同时运行多个编码 agent 与 shell 终端，每个 agent 可绑定独立的 git worktree 与分支以避免互相覆盖；支持平铺/浮动布局、会话跨重启保持、端到端加密的前端↔Worker 流量。架构分 Frontend（SolidJS）、Hub（Go，管理认证与中继，支持 SQLite/PostgreSQL/MySQL 等存储）与 Worker（出站连接，可位于 NAT 后）。支持 30+ 编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在一个工作区同时运行多个编码 agent，各自绑定 git worktree 与分支
- 前端↔Worker 采用混合后量子 Noise_NK 加密，Hub 仅路由不可读内容
- 三种组件架构：SolidJS 前端 + Go Hub + 出站连接的 Go Worker
- 浏览器或 Tauri 桌面端使用，会话跨重启保持

## 适用场景

- 同时管理三四个编码 agent 时不丢失分支归属
- 多 agent 共享仓库时避免互相覆盖工作成果
- 远程机器上的 agent 通过 Worker 出站连接接入工作区

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: LeapMux runs several coding agents and shell terminals in one workspace.
> L67: LeapMux includes one Go binary (`leapmux`), a SolidJS frontend, and a Tauri desktop shell.
> L82: - **Worker** — A Go process that keeps its own SQLite database. It connects **outbound** to the Hub, so it can oper

## 星数曲线

```mermaid
xychart-beta
    title "leapmux/leapmux 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 115 --> 125
    line [116, 118, 116, 119, 120, 121, 122, 124, 124]
```

2026-10-28 116 → 2026-11-30 124（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bab7b5ba3f9a` · [字段定义](../../DATASET.md)*
