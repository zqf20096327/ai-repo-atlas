# review-bench/ReviewBench

⭐ 135 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/review-bench/ReviewBench) · [官网](https://review-bench.ai) · 组织维护

**评测 AI 代码审查系统的可复现基准（25/219 真实 PR）**

GitHub 开发的代码审查 Agent 基准：对 219 个真实 PR 提供人工核验的 golden findings 作为参照集，按严重度、类别、语言、变更规模等维度对比 agent 输出与参照集的命中与误报。仓库含 25 任务测试集、219 任务全集、源仓库镜像（防上游失效）、分类器标注脚本、可自选 LLM judge 的本地评分 CLI，以及 Harbor 公共基准与门户提交流程。本地结果仅用于开发调优，榜单结果须走门户 final run；当前 final 提交暂停至 1.0 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 25 任务测试集 + 219 PR 全集，覆盖多语言与变更规模
- 每个任务附带人工核验的 golden findings 参照集
- 源仓库镜像化，上游删除后基准仍可运行
- 本地 judge CLI 可自选 LLM judge 进行私有评分

## 适用场景

- 将我的代码审查 agent 适配后提交到 leaderboard 评测
- 在本地用 golden set 调优自己的 reviewer 并避免误报
- 按严重度和类别维度分析审查 agent 的输出表现

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L4: ReviewBench, developed by GitHub, is an open, reproducible benchmark for evaluating AI code review systems on real-w
> L34:  Privately score findings for tuning with an LLM judge you choose.
> L168: To participate, you only need a thin adapter that lets ReviewBench run your

## 星数曲线

```mermaid
xychart-beta
    title "review-bench/ReviewBench 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 115 --> 136
    line [116, 118, 119, 120, 122, 123, 124, 125, 126, 125, 127, 128, 129, 131, 133, 134, 135, 135]
```

2026-11-22 116 → 2026-12-21 135（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `73940f341c07` · [字段定义](../../DATASET.md)*
