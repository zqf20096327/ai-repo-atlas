# dev-formata-io/limitr

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dev-formata-io/limitr) · [官网](https://limitr.dev) · 组织维护

**嵌入应用内的 AI 路由库：按客户预算/限流/计费控制每次模型调用**

Limitr 是以库形式运行在应用进程内的 AI 路由器，与独立网关服务器相对。它按客户维度执行预算、速率限制、用量计价（成本+20% 加价）、额度（credits）与模型降级（Opus→Sonnet→Haiku）等策略；策略文件支持 Stof/YAML/JSON/TOML，路由各步骤可被策略代码替换并在沙箱中运行。提供 npm 与 PyPI 双语言 SDK，调用事件携带账单明细，可直接对接自有计费或可选的 Limitr Cloud（账单、预测、变更管理）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每客户维度的预算、限流、计价与额度管理，出自同一策略文件
- 模型降级与提供商故障切换（如 Opus→Sonnet→Haiku）
- 库形态运行于应用进程内，密钥与提示词不经过中间代理
- 策略可替换路由各步骤，沙箱执行且默认无网络/文件访问

## 适用场景

- 按客户套餐对模型调用做预算与限流，超限返回 429/403
- 给产品内嵌 credits 体系（如每月 500 credits，超出购买）
- 在应用内对每次调用做成本与毛利核算
- 用策略定义计划、席位、功能开关与计量计费

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16:  An open-source AI router that knows your customers: budgets, rate limits, usage-based pricing, model tiers, and fa
> L82: Gateways like LiteLLM, Portkey, and Bifrost are proxy servers your model calls go through. Limitr is a library your
> L133: Limitr isn't a proxy or a service your app calls. The router and the engine run inside your app, like any library:

## 星数曲线

```mermaid
xychart-beta
    title "dev-formata-io/limitr 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3fa1ea68c70e` · [字段定义](../../DATASET.md)*
