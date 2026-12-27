# atretador/unswarm

⭐ 21 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/atretador/unswarm) · [官网](https://unswarm.dev/) · 个人维护

**自托管的多机 LLM 推理基础设施控制平面与 API 聚合器**

由后端（.NET 10 + SQLite）、前端仪表盘（React/TS）与部署在各机器上的 Go Agent 组成：注册远程 Agent、编排运行模型服务器的 Docker 容器，通过 /v1/chat/completions 与 /v1/messages 提供 OpenAI/Anthropic 兼容代理，并在 VRAM 有限时按需加载/卸载模型（互斥/共置模型分组、会话亲和调度）。另提供基准测试、用量分析、成本预算与 API Key 访问控制。面向需要自托管多模型推理的开发者/团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨多机注册 Agent 并编排模型服务器容器，控制面与推理数据面分离
- OpenAI/Anthropic 双格式代理与请求/工具调用/流式翻译
- 基于 VRAM 约束的模型分组与按需加载/卸载调度
- 用量分析、成本预算与按 Provider/模型范围的 API Key 授权

## 适用场景

- 在有限 VRAM 的机器池上托管多个模型并通过统一 API 端点访问
- 多 Agent 工作流中不同工具调用不同模型而无需各自部署
- 混合自托管与云端推理端点并做降级路由与成本核算

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L7: A self-hosted control plane for managing LLM inference infrastructure across multiple machines. Unswarm lets you reg
> L82: |**Backend**|C# / .NET 10, EF Core, SQLite|REST API + WebSocket server. Manages models, containers, scheduling, ben
> L96: - **OpenAI- and Anthropic-Compatible Proxy** — Backend exposes `/v1/chat/completions` and `/v1/messages` and routes

## 星数曲线

```mermaid
xychart-beta
    title "atretador/unswarm 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-27"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-28 17 → 2026-12-27 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d78fcd18eedb` · [字段定义](../../DATASET.md)*
