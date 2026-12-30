# mnfst/llm-gateway

⭐ 7,735 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/mnfst/llm-gateway) · [官网](https://manifest.build) · 组织维护

**自托管 LLM 网关：统一接入 API 密钥、订阅与本地模型**

面向 AI agent 与应用的开源 LLM 网关，将 API 密钥、订阅与本地模型接入单一 OpenAI 兼容端点，按请求路由到对应模型。内置 34 个 provider 连接，支持 700+ 模型与自定义 OpenAI/Anthropic 兼容端点；提供请求完整日志、按 tag 拆分支出的成本追踪与预算上限、失败时跨模型 fallback，以及 "model":"auto" 自动选型。以 Docker 镜像分发，支持 Railway/Render/AWS/GCP 等多种一键部署；另提供 $19/月云版本。npm 自托管路径已不再支持。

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

- 34 个内置 provider 连接与 17 种订阅流，700+ 模型统一路由
- OpenAI 兼容端点，"model":"auto" 自动选择模型
- 逐请求成本追踪、按 tag 预算上限与通知
- 失败跨模型 fallback 与请求完整日志（含错误）

## 适用场景

- 为多个 AI 应用聚合 API 密钥并统一计量支出
- 在多个 provider 间做故障切换
- 把订阅额度与本地模型纳入同一网关管理
- 自托管掌控企业 AI 基础设施

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L30: Manifest LLM Gateway is an open-source LLM gateway for AI agents and apps. Connect your API keys, subscriptions, an
> L72: Manifest connects to **700+ models through 34 built-in provider connections** plus any custom OpenAI/Anthropic-comp

## 星数曲线

```mermaid
xychart-beta
    title "mnfst/llm-gateway 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7656 --> 7742
    line [7663, 7665, 7669, 7672, 7675, 7677, 7689, 7699, 7701, 7704, 7703, 7705, 7706, 7713, 7712, 7715, 7714, 7718, 7719, 7722, 7724, 7726, 7727, 7735]
```

2026-12-01 7,663 → 2026-12-30 7,735（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `99268aa17ae8` · [字段定义](../../DATASET.md)*
