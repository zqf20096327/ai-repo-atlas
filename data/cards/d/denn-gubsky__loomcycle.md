# denn-gubsky/loomcycle

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/denn-gubsky/loomcycle) · [官网](https://loomcycle.dev) · 个人维护

**自托管 Agent 系统内核：单 Go 二进制承载 agent 循环与数据基座**

一个自托管的 agent 系统内核，以约 80 MB 的单个 Go 二进制分发，内置 agent 循环、双时态记忆、文档存储、多 agent 状态机 Teams、Decision 工具、模型不可见的 Crypto 工具、无痕运行与工作区隔离。应用经 HTTP、gRPC、MCP、TypeScript 或 Python 适配器接入，配置驱动的多提供商路由。支持多副本 HA 与部署快照，以 Apache-2.0 发布，提供 Homebrew、多架构 Docker 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Go 二进制内置 agent 循环、记忆、文档、Teams 与工具集
- 经 HTTP/gRPC/MCP/TS/Python 适配器集成到既有应用栈
- 配置驱动的六提供商路由，含分级 fallback 与模型别名
- 工作区在无凭证 worker 上运行命令，卷默认按次临时

## 适用场景

- 为自有应用接入一个自托管的 agent 运行时
- 用 Teams 状态机编排多 agent 工作流
- 在本地沙箱中运行 agent 命令而不暴露凭证
- 用 Decision 工具获得受限选项集上的类型化概率输出

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An agent-system kernel you self-host.
> L19: **An agent-system kernel you self-host.** loomcycle is one Go binary, ~80 MB. It owns the agent loop and ships with
> L21: **Integrates however your stack already works.** Your app calls loomcycle over HTTP, gRPC, MCP, the TypeScript adap

## 星数曲线

```mermaid
xychart-beta
    title "denn-gubsky/loomcycle 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-30 18 → 2026-12-29 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `84f4ca5a5630` · [字段定义](../../DATASET.md)*
