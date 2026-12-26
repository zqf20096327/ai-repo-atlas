# nuxt/nuxt-evals

⭐ 55 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nuxt/nuxt-evals) · [官网](https://nuxt.com/evals) · 组织维护

**测试 AI 模型 Nuxt 编码能力的评测集与自动化跑板工具**

基于 @vercel/agent-eval 的评测仓库，包含一组自包含的 Nuxt 项目评测：每个评测提供有缺陷的起始代码与隐藏的 vitest 断言，agent 修复后按测试判定通过与否。结果按指纹记忆化避免重跑，检测并作废读取评测文件的转录，按 token 用量与目录价导出均次成本。部署在 Vercel 上的 agent 通过 GitHub issue 面板按需触发评测、模型注册与结果发布。评测经 AI Gateway 计费，产生实际费用。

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

- 评测为自包含 Nuxt 项目：损坏起始代码 + 隐藏 vitest 断言
- 结果按文件/配置指纹记忆化，未变更不重跑
- 检测 agent 读取评测文件的转录并标记结果 invalid
- 每日自动 agent 维护看板、注册新模型、发布结果到 nuxt.com

## 适用场景

- 衡量各模型对 Nuxt 编码任务的修复能力
- 为框架生态注册并持续评测新发布的模型
- 检查模型是否通过翻阅仓库评测文件作弊

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Agent evaluations for Nuxt coding tasks, powered by `@vercel/agent-eval`.
> L119: Each eval is a self-contained Nuxt project in `evals/`. Most evals provide broken or suboptimal starter code that 
> L146: Follow the checklist in AGENTS.md: the experiment config, its display name, harness name and list price, a row in 

## 星数曲线

```mermaid
xychart-beta
    title "nuxt/nuxt-evals 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-27 54 → 2026-12-26 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `187c08118efd` · [字段定义](../../DATASET.md)*
