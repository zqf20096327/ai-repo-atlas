# atretador/unswarm

⭐ 21 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/atretador/unswarm) · [官网](https://unswarm.dev/) · 个人维护

**自托管 LLM 推理基础设施控制平面：跨机器编排模型容器与统一 API 入口**

由 .NET 后端、Go agent 与 React 前端组成的自托管控制平面，用于管理多台机器上的 LLM 推理基础设施。核心机制是模型切换调度：每个模型预置一个运行推理服务器（llama.cpp、vLLM 等）的容器，请求到来时按需加载/卸载容器，并通过 /v1/chat/completions 提供 OpenAI 兼容的统一入口。支持独占/共存模型组、会话亲和（可配置 dwell 窗口）、推理队列、云 provider 注册与路由 fallback 链、基准测试、用量分析与成本预算。适用于模型多而单模型并发低的负载；README 明确说明不适合单模型高吞吐服务。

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

- OpenAI 兼容代理端点 /v1/chat/completions，统一路由到各 agent 上的容器或云端 provider
- 独占组/共存组模型分组与会话亲和机制，减少 tool-call 间隙的模型换载抖动
- 路由 profile 支持按优先级 fallback（本地优先回落云端）
- 用量分析、成本预算与 API key 访问控制

## 适用场景

- 在有限 VRAM 的机器上托管多个模型并按需切换加载
- 为多 agent 工作流提供单一 API 端点访问不同模型
- 混合本地与云端 provider 并配置 fallback 链
- 集中监控多台机器的容器、GPU/CPU 指标与请求用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: A self-hosted control plane for managing LLM inference infrastructure across multiple machines. Unswarm lets you reg
> L96: - **OpenAI-Compatible Proxy** — Backend exposes `/v1/chat/completions` that routes requests to the correct agent an
> L113: - **Cloud Providers** — Register external cloud inference providers (any OpenAI-compatible endpoint, e.g. OpenAI o

## 星数曲线

```mermaid
xychart-beta
    title "atretador/unswarm 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-27 17 → 2026-12-26 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `824a7a03d04a` · [字段定义](../../DATASET.md)*
