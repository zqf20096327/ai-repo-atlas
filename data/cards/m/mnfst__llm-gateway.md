# mnfst/llm-gateway

⭐ 7,677 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mnfst/llm-gateway) · [官网](https://manifest.build) · 组织维护

**给 AI agent 和应用用的开源 LLM 网关：统一接入多提供商**

开源 LLM 网关，将 API key、订阅和本地模型汇接到一个 OpenAI 兼容端点，按请求路由到对应模型。功能包括自定义路由、成功与错误的完整请求日志、费用追踪与限额通知、失败时跨模型 fallback。内置 35 个提供商连接（300+ 模型）并支持任意 OpenAI/Anthropic 兼容自定义端点，支持 18 种订阅复用流程。以 Docker 镜像分发，也提供 $19/月的云版本；旧的 npm 自托管路径已停止支持。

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

- OpenAI 兼容端点统一路由 35 个内置提供商连接与自定义端点
- "model": "auto" 自动选择模型，失败请求跨模型 fallback
- 逐条请求日志、按美元计的费用追踪与限额通知
- 支持 API key、18 种订阅流程与本地模型三种接入方式

## 适用场景

- 为多个 AI 应用提供统一网关，避免单一提供商锁定
- 追踪并控制团队在多个模型提供商上的支出
- 将 ChatGPT/Claude 订阅与 API key、本地模型混合复用
- 查询失败时自动切换到备用模型保持服务可用

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest LLM Gateway is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, an
> L71: Manifest connects to **300+ models through 35 built-in provider connections** plus any custom OpenAI/Anthropic-comp

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/llm-gateway 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7589 --> 7685
    line [7597, 7626, 7630, 7628, 7630, 7632, 7636, 7637, 7639, 7641, 7647, 7649, 7651, 7653, 7654, 7658, 7659, 7660, 7663, 7665, 7669, 7672, 7675, 7677, 7677]
```

2026-11-07 7,597 → 2026-12-07 7,677（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7eed761b5144` · [字段定义](../../DATASET.md)*
