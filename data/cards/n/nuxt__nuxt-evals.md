# nuxt/nuxt-evals

⭐ 55 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/nuxt/nuxt-evals) · [官网](https://nuxt.com/evals) · 组织维护

**测试 AI 模型 Nuxt 编码能力的评测仓库**

基于 @vercel/agent-eval 构建的评测仓库，用一组自包含的 Nuxt 项目（提供带缺陷的起始代码）让编码 agent 修复，再以隐藏的 vitest 断言判定结果；结果按指纹记忆化，导出为带平均成本的 agent-results.json。部署在 Vercel 上的 agent 通过 issue 面板按需执行 sweep、登记新模型与发布结果。模型调用经 vercel-labs AI Gateway，evals 花费由维护者付费，非维护者无法运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 eval 是自包含 Nuxt 项目：症状式提示词 + 隐藏的 vitest 断言
- 结果按指纹记忆化并检测 sandbox 内读答案的作弊行为（valid: false）
- 导出含 token 统计与 MODEL_PRICING 定价的 avgCostUsd 成本
- 部署在 Vercel 的 agent 按调度更新面板、登记新模型并发布结果

## 适用场景

- 衡量各编码模型在 Nuxt 任务上的表现
- 为 Nuxt 社区提交新的评测用例
- 通过 PR 按清单登记新模型参与评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Agent evaluations for Nuxt coding tasks, powered by `@vercel/agent-eval`.
> L148: Mirrors nextjs.org/evals. The published board has two tiers:

## 星数曲线

```mermaid
xychart-beta
    title "nuxt/nuxt-evals 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-22"]
    y-axis "stars" 51 --> 56
    line [52, 54, 55, 55]
```

2026-11-23 52 → 2026-12-22 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cc87a18d1832` · [字段定义](../../DATASET.md)*
