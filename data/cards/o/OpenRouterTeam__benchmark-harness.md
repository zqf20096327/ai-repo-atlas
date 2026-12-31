# OpenRouterTeam/benchmark-harness

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OpenRouterTeam/benchmark-harness) · [官网](https://openrouter.ai) · 组织维护

**OpenRouter 的 LLM 基准评测工具链，可复现运行评测**

OpenRouter 将内部基准评测工具外部化发布的 TypeScript harness，用于在其基础设施上大规模运行 LLM 基准并快速迭代。基于 bun 运行，通过 OPENROUTER_API_KEY 或 workload identity federation（OIDC token 交换短期访问令牌，支持 GCP 元数据服务器或本地 gcloud 命令）认证。CLI 指定基准名（如 gpqa_diamond）、模型与 limit 参数执行评测。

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

- 可复现的 LLM 基准评测 CLI（如 gpqa_diamond）
- 支持 API key 与 workload identity federation 两种认证方式
- OIDC token 自动刷新的短期访问令牌机制

## 适用场景

- 在自己的基础设施上规模化运行 LLM 基准评测
- 通过 workload identity 免 API key 地执行评测任务
- 对比不同模型在同一基准上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenRouter's internal benchmarking harness, externalized for transparency. We port benchmarks here so we can run the
> L7: OPENROUTER_API_KEY=... bun run bench -- --benchmark gpqa_diamond --model openai/gpt-4o-mini --limit 5

## 星数曲线

```mermaid
xychart-beta
    title "OpenRouterTeam/benchmark-harness 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 32, 32]
```

2026-12-02 28 → 2026-12-31 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `69eab3f314bd` · [字段定义](../../DATASET.md)*
