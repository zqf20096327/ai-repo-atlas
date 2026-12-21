# yabaninai/yabanin-core

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/yabaninai/yabanin-core) · [官网](https://yabanin.ai) · 组织维护

**自托管 AI 网关与控制平面：路由请求、管控访问与预算**

用 Go 编写的自托管 AI 网关，应用经 OpenAI/Anthropic 兼容 API 接入，请求路由到模型提供商。提供自动模型路由（easy/medium/hard 分类器）、重试与熔断、精确与语义缓存、影子模式、按组织的密钥与预算控制。策略管道含 20 个内置检测器/改写器（PII、密钥、提示注入）与脚本化条件引擎；支持 agent/MCP 治理、OIDC SSO、Ed25519 签名请求记录、成本与 CO₂e 估算报表。当前为 Developer Preview，生产就绪性未声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic 兼容 API 与 Codex 风格 /v1/responses 路由
- 确定性任务分类器路由、重试/回退/熔断、KV-cache 会话亲和
- YAML 策略管道：20 个内置检测器与 expr/lua/starlark 条件引擎
- 成本、credits、token 与 CO₂e 分开的用量报表及离线支出审计

## 适用场景

- 为团队统一管理多个模型提供商的 API 访问与预算
- 为编码 agent 分配独立身份、每日预算与令牌上限
- 在请求链路上实施 PII 脱敏与提示注入防护策略
- 离线导出支出审计报告核对成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: Yabanin Core is a self-hosted AI gateway. Connect applications through
> L7: OpenAI-compatible or Anthropic-compatible APIs, route requests to model
> L8: providers, manage access and budgets, and inspect request logs and usage.

## 星数曲线

```mermaid
xychart-beta
    title "yabaninai/yabanin-core 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-19", "2026-12-21"]
    y-axis "stars" 10 --> 19
    line [11, 12, 18, 18]
```

2026-11-22 11 → 2026-12-21 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4a66d1fe417e` · [字段定义](../../DATASET.md)*
