# OpenRouterTeam/benchmark-harness

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/OpenRouterTeam/benchmark-harness) · [官网](https://openrouter.ai) · 组织维护

**OpenRouter 的 LLM 基准评测工具：可复现跑分与评估**

OpenRouter 内部使用的基准评测工具外部化版本，用于在基础设施上规模化运行基准测试并快速迭代。通过 bun 安装运行，命令行指定基准（如 gpqa_diamond）、模型与 limit 参数执行评测；支持通过 --cost-tier 选择路由成本档位（low/medium/high），配合 Jev 路由插件及 openrouter/auto、openrouter/auto-beta 使用。运行需配置 OPENROUTER_API_KEY，改进提案需参照 CONTRIBUTING.md，安全问题按 SECURITY.md 私下报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持指定基准、模型与 limit 的命令行评测运行
- 路由成本档位（low/medium/high）选择并下发对应插件参数
- 成本档位与 reasoning effort 为相互独立的设置

## 适用场景

- 在 OpenRouter 基础设施上规模化复现 LLM 基准测试
- 对比不同成本档位下路由模型的评测结果
- 对当前 live 路由策略或指定实验配置进行基准评估

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenRouter's internal benchmarking harness, externalized for transparency. We port benchmarks here so we can run the
> L7: OPENROUTER_API_KEY=... bun run bench -- --benchmark gpqa_diamond --model openai/gpt-4o-mini --limit 5

## 星数曲线

```mermaid
xychart-beta
    title "OpenRouterTeam/benchmark-harness 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-13", "2026-12-22"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-23 27 → 2026-12-22 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ed2dd9c06d4f` · [字段定义](../../DATASET.md)*
