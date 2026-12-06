# euron-sde-team/euron-open-ai-api-gateway

⭐ 3 · TypeScript · MIT · 推送 2026-10-28 · [GitHub](https://github.com/euron-sde-team/euron-open-ai-api-gateway) · 组织维护

**自托管 AI API 网关：一键多模型计费转售**

自托管的 AI API 网关：对外暴露一个 API key，兼容 OpenAI 与 Anthropic 两种 SDK 格式（改 base URL 与 key 即接入），支持 chat、embeddings、images、speech、transcriptions 端点与流式、双向格式翻译。运营者接入多个上游、按模型设成本与加价，用户以美元（Stripe）或卢比（Razorpay）预充值。内置原子化余额预留与结算账本、webhook 幂等、failover 路由与熔断器、密钥模型白名单与限额，及开发者控制台与管理后台。技术栈 Express/Postgres/Next.js/Terraform，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 key 兼容 OpenAI 与 Anthropic 两种格式，双向翻译并支持流式
- 请求前预留余额、事务内结算、append-only 账本的计费机制
- 按优先级 failover、每路由熔断器与健康探针
- Stripe（USD）与 Razorpay（INR）充值，按订单锁定汇率

## 适用场景

- 向客户或内部团队转售模型访问并赚取差价
- 统一管理多个上游 provider 的 key、成本与健康状态
- 为团队提供带预算、限额与用量审计的模型接入平台

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L37: **Euron Open AI API Gateway** is an open-source, self-hosted **AI API gateway**: one API key
> L40: **Anthropic** SDK at it, change the base URL and the key, and keep your code. Behind the key, an
> L114: - **One key, both formats.** `/v1/chat/completions` and `/v1/messages` both reach every chat

## 星数曲线

```mermaid
xychart-beta
    title "euron-sde-team/euron-open-ai-api-gateway 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bc92531dcec2` · [字段定义](../../DATASET.md)*
