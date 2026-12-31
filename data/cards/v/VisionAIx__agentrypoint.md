# VisionAIx/agentrypoint

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/VisionAIx/agentrypoint) · [官网](https://agentrypoint.com) · 组织维护

**用真实浏览器测试 AI agent 能否在你的电商店完成购买流程**

面向电商店主的 agent 购买旅程测试引擎：按 journey.yaml 描述目标，驱动 agent 在真实浏览器中执行任务，并依据页面内容与店铺购物车数据判定结果（多次运行取通过率），失败时按固定规则归档唯一原因并生成含截图、视频、请求记录与修复建议的 HTML 报告。安全规则为代码实现：拒绝支付下单、限制站点内访问、模型仅有浏览器动作。支持 Shopify/WooCommerce 购物车数据读取、GitHub Actions CI 集成、测试店下单校验与访问日志中的 AI agent 流量统计。需 Node.js 24 及以上。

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

- 多次运行取通过率，失败按固定规则归档为唯一原因并给出修复建议
- 判定依据页面与店铺购物车数据，不采信 agent 自述
- 安全规则为代码实现：拒绝支付、限制站点、模型仅有浏览器动作
- 提供演示店七种注入故障的自测用例与无脚本 HTML 报告

## 适用场景

- 测试自己的 Shopify/WooCommerce 店铺对 AI agent 购买的可访问性
- 在 CI 中用 PR 触发 agent 检查并在构建产物中查看报告
- 统计 access log 中命名 AI agent 的请求量及被拒数
- 在测试店副本上验证测试订单的折扣、运费、税费与 webhook

## 场景标签

`浏览器自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L21: **Test whether an AI agent can complete a purchase journey on your store, and if not, where it
> L218: - Agents and models: harnesses, profiles and model providers
> L236: |`@agentrypoint/models`|`packages/adapters/model`|Clients for OpenAI-compatible model providers and for Claude.|

## 星数曲线

```mermaid
xychart-beta
    title "VisionAIx/agentrypoint 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 21
    line [12, 16, 20, 20]
```

2026-12-27 12 → 2026-12-31 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ac3ba6632645` · [字段定义](../../DATASET.md)*
