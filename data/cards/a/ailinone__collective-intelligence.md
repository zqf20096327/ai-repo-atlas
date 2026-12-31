# ailinone/collective-intelligence

⭐ 257 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ailinone/collective-intelligence) · [官网](https://ailin.one) · 组织维护

**通过多策略协调十余万模型生成可审计结果的集体智能引擎**

以 OpenAI 兼容 API 形式提供的服务：不将请求路由到单一模型，而是通过 32 种注册策略（共识、盲辩、专家小组、成本级联、best-of-N 验证等）协调多个模型协作。内置持续发现引擎自动扫描并索引约 10 万个模型（约 90 个 provider 集成），按任务语义实时选择模型团队；每次请求输出 ailin_metadata 溯源（策略、模型、裁决者、分项成本），并支持每请求 max_cost 上限与租户隔离。客户端仅需替换 base_url。README 声明部分层尚在成熟中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API，任意 OpenAI SDK/curl 仅改 base_url 即可接入
- 32 种注册协调策略，含 ailin-auto 保守级联自动选路
- 持续发现引擎自动索引新模型，无需硬编码模型清单
- 每请求完整决策溯源（ailin_metadata）与成本上限控制

## 适用场景

- 用多个模型交叉验证降低单模型输出风险
- 对生产流量要求每条决策可审计、成本可控
- 在大规模模型生态中按任务自动选择模型组合

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L60: **This is not multi-model routing. This is not an API gateway. This is
> L202:     SDK[Any OpenAI SDK / curl<br/>base_url swap only] --> GW[OpenAI-compatible API]
> L207: *In text: a request enters through the OpenAI-compatible API from any OpenAI SDK or curl client (only the base_url

## 星数曲线

```mermaid
xychart-beta
    title "ailinone/collective-intelligence 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 226 --> 259
    line [228, 229, 233, 236, 237, 238, 239, 241, 244, 246, 251, 254, 255, 257, 257]
```

2026-12-02 228 → 2026-12-31 257（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `21bb10b6f1ab` · [字段定义](../../DATASET.md)*
