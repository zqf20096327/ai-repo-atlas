# ailinone/collective-intelligence

⭐ 238 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/ailinone/collective-intelligence) · [官网](https://ailin.one) · 组织维护 · 中文 README

**让大量 AI 模型以 32 种策略协同生成结果的集体智能引擎**

Ailin¹ 是一个开源集体智能引擎：通过持续发现引擎索引约 90 个 provider 集成的模型池，按 32 种注册策略（共识、盲辩、专家小组、best-of-N 等）对请求实时组队协调，并记录每次决策的审计溯源。对外提供 OpenAI 兼容 API（仅需替换 base_url），支持按请求成本上限、租户隔离与多模态输出及确定性文件生成。README 顶部声明其对比前沿模型的基准已被撤回待重测，自有模型权重尚未训练，多个层级仍在成熟中。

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

- 32 种注册协调策略，含共识、盲辩、专家小组、cost-cascade、best-of-N
- 发现引擎自动索引新模型，语义化按请求组队，无需硬编码模型列表
- 每次请求输出 ailin_metadata 溯源：策略、参与模型、最终决策者、子调用成本与分歧
- OpenAI SDK/curl 仅替换 base_url 即可接入

## 适用场景

- 在单模型之外以多模型协调方式运行推理请求
- 需要每条请求可审计模型选择与成本记录的场景
- 按任务需求自动选择不同能力模型的推理接入层

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L59: **This is not multi-model routing. This is not an API gateway. This is
> L70: that principle as an engineering platform: a discovery engine that indexes
> L71: 103,224 models, dozens of coordination strategies, an audit substrate that
> L203:     SDK[Any OpenAI SDK / curl<br/>base_url swap only] --> GW[OpenAI-compatible API]

## 星数曲线

```mermaid
xychart-beta
    title "ailinone/collective-intelligence 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 227 --> 239
    line [228, 229, 233, 236, 237, 238]
```

2026-11-19 228 → 2026-12-18 238（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `32fa55b0f298` · [字段定义](../../DATASET.md)*
