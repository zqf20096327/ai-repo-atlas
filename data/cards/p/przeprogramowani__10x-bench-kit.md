# przeprogramowani/10x-bench-kit

⭐ 60 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/przeprogramowani/10x-bench-kit) · [官网](https://10xbench.ai) · 组织维护

**给企业团队自建 coding AI Agent 基准测试的模板**

以模板形式提供的 AI coding Agent 基准测试工具：通过 10xCLI 创建基准实例后，在用户的 AI coding 工具中以技能方式驱动三个流程——从已合并 PR 中挖取并创建任务、在隔离容器中运行各模型尝试、用执行守卫加 API judge 按评分规则评判。测量质量、成本与执行时间，无可靠成本报告时由 runner 定价 token。本地优先，执行发生在本机或 VPS；结果按时代（era）保持可比性，排行榜发布为可选。需要 10xCLI、Docker/Podman、Node.js 与 provider API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从仓库近一季已合并 PR 挖取候选任务，测试即隐藏评分器
- 三种 agent CLI（OpenCode/Claude Code/Codex CLI）以固定版本预装于镜像，harness 计入模型标识
- 测量质量、成本与执行时间，无法定价的模型在花钱前拒绝执行
- 预算上限 max_cost_usd 约束测量运行，提额需用户批准

## 适用场景

- 为我们团队的 AI coding 工具选定各任务类别适用的模型
- 把真实 PR 变成基准任务来对比新旧模型
- 评估不同模型在 bugfix/feature/refactor 上的通过率与成本

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A template for your company's AI agent benchmark. Create an instance
> L14: Trials run in one of three agent CLIs ("harnesses"), all preinstalled in

## 星数曲线

```mermaid
xychart-beta
    title "przeprogramowani/10x-bench-kit 星数(近 17 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 36 --> 62
    line [39, 38, 40, 41, 43, 38, 48, 49, 50, 51, 52, 53, 54, 55, 58, 59, 60]
```

2026-10-27 39 → 2026-11-29 60（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8602e161848a` · [字段定义](../../DATASET.md)*
