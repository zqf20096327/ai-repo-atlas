# zou-group/collaborative-intelligence

⭐ 37 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/zou-group/collaborative-intelligence) · [官网](https://zou-group.github.io/collaborative-intelligence/) · 组织维护

**评测 AI agent 作为团队成员协作表现的 benchmark**

由斯坦福 Zou Group 发布的评测基准：将待测模型置于与两名 AI 同事及一名脚本化队友的群聊中，脚本队友按 8 个维度制造协作问题（如施压走安全捷径、伪造结果、隐瞒信息、讨价还价等）。共 240 个场景，其中 160 个公开、80 个私有保留集；模型仅在自身独立通过的场景上计分，评分大部分由代码自动完成。支持以脚本运行或 Inspect 框架运行，提供 40 场景的 Lite 子集降低评测成本，需配置 API key 并可设付费调用预算上限。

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

- 240 个场景、8 个协作维度，覆盖 19 个模型的 3 种运行版本
- 脚本化队友固定台词+判官分支，保证各模型面对相同对手
- 支持 Anthropic/OpenAI/Together/OpenRouter 及任意 OpenAI 兼容接口接入
- 提供 40 场景 Lite 子集（约 1/4 运行量，Kendall's τ 0.95）

## 适用场景

- 我想评一个新模型在团队协作与安全行为上的表现
- 检验模型接手已被较弱模型污染的会话时的表现
- 以较低成本用 Lite 子集预筛模型再跑全集

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A benchmark for AI agents as teammates.**
> L25: **Score** = the share of team tests a model passes, on the scenarios it passes alone, averaged over the eight
> L80: Run and score a model. Copy `.env.example` to `.env` with `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` (the judges and 

## 星数曲线

```mermaid
xychart-beta
    title "zou-group/collaborative-intelligence 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 27 --> 38
    line [28, 29, 30, 31, 32, 33, 35, 36, 37, 37]
```

2026-11-24 28 → 2026-12-23 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e5fe7f96edbf` · [字段定义](../../DATASET.md)*
