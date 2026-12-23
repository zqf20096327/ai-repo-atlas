# nuxt/nuxt-evals

⭐ 55 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/nuxt/nuxt-evals) · [官网](https://nuxt.com/evals) · 组织维护

**测试 AI 编码模型 Nuxt 能力的评测套件**

基于 @vercel/agent-eval 构建的 Nuxt 编码任务 agent 评测仓库。每个评测是 evals/ 目录下独立 Nuxt 项目：agent 拿到只描述症状的 PROMPT.md 与有缺陷的起始代码，修复后运行被隐匿的 EVAL.ts（vitest 断言）判定。结果按指纹去重重跑，导出时统计每次运行的平均成本（token 用量×目录价），并检测 agent 是否读取本仓库评测以作废结果。附带部署在 Vercel 上的自动化 agent：维护看板 issue、探测并注册新模型、向 nuxt.com 发布结果。运行需 OIDC token 或 AI Gateway key，评测产生费用。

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

- 每个评测为独立 Nuxt 项目：症状式提示+隐匿的 vitest 断言
- 按指纹记忆化结果，仅配置变更时重跑
- 导出含逐实验平均成本统计与目录价格校验
- 部署自动化 agent 维护看板、注册新模型并发布结果

## 适用场景

- 衡量编码 agent 完成 Nuxt 修复任务的表现
- 为新模型注册并纳入评测看板
- 向 evals/ 添加自定义 Nuxt 任务评测

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Agent evaluations for Nuxt coding tasks, powered by `@vercel/agent-eval`.
> L118: Each eval is a self-contained Nuxt project in `evals/`. Most evals provide broken or suboptimal starter code that 
> L145: Follow the checklist in AGENTS.md: the experiment config, its display name, harness name and list price, a row in 

## 星数曲线

```mermaid
xychart-beta
    title "nuxt/nuxt-evals 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-23"]
    y-axis "stars" 51 --> 56
    line [52, 54, 55, 55]
```

2026-11-24 52 → 2026-12-23 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `820c658a4df0` · [字段定义](../../DATASET.md)*
