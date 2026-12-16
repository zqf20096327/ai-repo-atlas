# mnfst/llm-gateway

⭐ 7,705 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mnfst/llm-gateway) · [官网](https://manifest.build) · 组织维护

**为 AI 应用与 agent 提供统一 OpenAI 兼容端点的开源 LLM 网关**

自托管的 LLM 网关：把 API key、订阅账户与本地模型接入同一个 OpenAI 兼容端点，按请求路由到对应模型。提供自定义路由（API key/订阅/本地模型/自定义 provider）、成功与错误的完整请求日志、费用追踪与限额通知、查询失败时的模型 fallback。通过 Docker 镜像分发，支持 Railway/Render/AWS/GCP 等多种一键部署路径；另有 $19/月的云版本。旧 npm 自托管路径已不再支持。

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

- 700+ 模型、35 个内置 provider 连接，统一 OpenAI 兼容端点
- 18 种订阅复用流程与 BYOK API key 接入
- 请求级费用追踪、限额通知与失败 fallback 路由
- 完整请求体日志（含错误消息）与可持久化录制存储

## 适用场景

- 为多个 AI 应用统一管理各家模型 API key 并路由请求
- 追踪和限制团队的 LLM 调用开销
- 在模型请求失败时自动切换备用模型
- 把 ChatGPT/Claude 等订阅与本地模型接入同一端点

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest LLM Gateway is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, an
> L32: - 🔀 Custom Routing: API keys, Subscriptions, Local models, Custom providers
> L71: Manifest connects to **700+ models through 35 built-in provider connections** plus any custom OpenAI/Anthropic-comp

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/llm-gateway 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7631 --> 7711
    line [7637, 7639, 7641, 7647, 7649, 7651, 7653, 7654, 7658, 7659, 7660, 7663, 7665, 7669, 7672, 7675, 7677, 7689, 7699, 7701, 7704, 7703, 7705]
```

2026-11-17 7,637 → 2026-12-16 7,705（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bcac2ed5153a` · [字段定义](../../DATASET.md)*
