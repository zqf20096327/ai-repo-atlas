# OpenRouterTeam/benchmark-harness

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/OpenRouterTeam/benchmark-harness) · [官网](https://openrouter.ai) · 组织维护

**给开发者和评测者：可复现运行 LLM 基准测试的 harness**

OpenRouter 内部基准测试 harness 的对外开源版本，用 TypeScript 编写、以 Bun 运行，支持按 ID 运行 MMLU-Pro、GPQA Diamond、MMMU-Pro Vision、ProfBench、Tau 套件、工具调用与搜索套件等基准。机制上提供每请求的本地路由策略（definePolicy/runBenchmarkById）、可替换 solver、状态持久化与 token/成本/时延回执记录，结果写入本地文件与 Parquet。安全限制包括：回调为无沙箱的可信宿主代码、不支持通过 job JSON 加载代码。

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

- 按 benchmark ID 可复现运行多个内置基准（GPQA、MMLU-Pro、Tau 等）
- 每请求路由策略：决策只改模型，prompt 构造与评分独立
- solver 可整体替换且仍由原 scorer 评分
- 回执记录成本、token 明细、缓存命中、HTTP 状态与时延

## 适用场景

- 在自己的基础设施上规模化运行 LLM 基准
- 对比不同模型路由策略在基准上的表现
- 替换默认 solver 评测外部 agent 的基准成绩

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenRouter's internal benchmarking harness, externalized for transparency. We port benchmarks here so we can run the
> L7: OPENROUTER_API_KEY=... bun run bench -- --benchmark gpqa_diamond --model openai/gpt-4o-mini --limit 5

## 星数曲线

```mermaid
xychart-beta
    title "OpenRouterTeam/benchmark-harness 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-13", "2026-12-25"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-26 27 → 2026-12-25 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1ebc0203b54a` · [字段定义](../../DATASET.md)*
