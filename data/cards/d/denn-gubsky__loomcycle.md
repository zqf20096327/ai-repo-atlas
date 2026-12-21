# denn-gubsky/loomcycle

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/denn-gubsky/loomcycle) · [官网](https://loomcycle.dev) · 个人维护

**自托管 agent 系统内核：为多 agent 系统提供运行时底座**

一个约 80 MB 的 Go 单二进制自托管 agent 系统内核，负责持有 agent loop，并内置记忆（双时态实体图、向量/SQL/键值四类）、文档存储、Decision 工具、模型不可见密钥的 Crypto 工具、多 agent 状态机工作流（Teams）、可视化画布 LoomBoard、无凭据 workspace 执行与部署快照等子系统。应用通过 HTTP、gRPC、MCP、TypeScript/Python 适配器接入；provider 路由经配置驱动，支持多副本 HA（Postgres）。面向需要自托管大规模 agent 系统的开发团队。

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

- 单 Go 二进制承载 agent loop、记忆、文档、Teams、Decision、Crypto 等子系统
- 六个 LLM provider 经统一 Provider 接口原生 HTTP 接入，配置驱动的分级路由与回退
- 多 agent 状态机工作流（TeamDef）与可视化 LoomBoard 画布
- workspace 在无凭据 worker 上运行 agent 命令，容器隔离、按 run 临时卷

## 适用场景

- 为自托管的多 agent 应用提供统一运行时与记忆/文档底座
- 让本地小模型通过工具使用 harness 调用工具
- 用状态机 TeamDef 编排多 agent 工作流并可视化调试
- 通过部署快照在多个部署间迁移和校验整套配置

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **An agent-system kernel you self-host.** loomcycle is one Go binary, ~80 MB. It owns the agent loop and ships with
> L21: **Integrates however your stack already works.** Your app calls loomcycle over HTTP, gRPC, MCP, the TypeScript adap
> L45: |**Providers**|Anthropic, OpenAI, DeepSeek, Gemini, Ollama (cloud + local) over native HTTP with no vendor SDK, beh

## 星数曲线

```mermaid
xychart-beta
    title "denn-gubsky/loomcycle 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2057f67f9a20` · [字段定义](../../DATASET.md)*
