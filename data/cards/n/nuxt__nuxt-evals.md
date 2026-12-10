# nuxt/nuxt-evals

⭐ 55 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nuxt/nuxt-evals) · [官网](https://nuxt.com/evals) · 组织维护

**评测 AI 模型完成 Nuxt 编码任务能力的评估集与榜单**

基于 @vercel/agent-eval 的 Nuxt 编码任务评测工程：每个 eval 是一个含损坏或次优起始代码的自包含 Nuxt 项目，模型以 agent 身份按症状描述修复代码，再用隐藏的 vitest 断言判分。按指纹记忆化避免重跑，结果导出为 agent-results.json 并计算平均成本，通过部署在 Vercel 上的 agent 自动维护榜单并发布到 nuxt.com/evals。运行需 OIDC 凭证与 AI Gateway key，评测按次计费，由维护者通过 dashboard 勾选触发。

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

- 22 个 Nuxt 修复类 eval，起始代码有缺陷、断言对 agent 隐藏
- 结果按指纹记忆化，仅在 eval 文件或配置变化时重跑
- 导出时从 transcript 读取 token 用量并按 MODEL_PRICING 计算平均成本
- Vercel 上部署的 agent 按日调度更新 dashboard、探测新模型、发布结果

## 适用场景

- 测量各编码模型在 Nuxt 任务上的通过情况并发布榜单
- 为 Nuxt 框架补充新的编码评测用例
- 注册新模型并纳入 tier-1 评测轮次

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Agent evaluations for Nuxt coding tasks, powered by `@vercel/agent-eval`.
> L113: Each eval is a self-contained Nuxt project in `evals/`. Most evals provide broken or suboptimal starter code that 
> L54: |`model-watch`, daily|Reads the AI Gateway catalog, probes new flagship models against the team's provider allowlis

## 星数曲线

```mermaid
xychart-beta
    title "nuxt/nuxt-evals 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-25", "2026-11-28", "2026-12-10"]
    y-axis "stars" 51 --> 56
    line [52, 54, 55, 55]
```

2026-11-11 52 → 2026-12-10 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2bae2e4e87fb` · [字段定义](../../DATASET.md)*
