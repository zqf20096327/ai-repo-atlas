# schalkneethling/skills-autoresearch-flue

⭐ 17 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/schalkneethling/skills-autoresearch-flue) · 个人维护

**基于 Flue 的 agent skill 自动研究与评测工具**

构建于 Flue 之上的 alpha 阶段 skill 自动研究工具：对种子 skill 按项目 fixture 运行评测，由研究模型改进 skill，再对候选 skill 复跑评测。流程拆分为 Researcher/Producer/Judge 三个阶段并分配不同模型，避免 Producer 自评。提供 baseline/smoke/research/evaluate/calibrate/determinize 等 CLI 命令，输出运行日志、评测分数与确定性改进建议。凭据通过 Varlock 与 1Password 加载；仅提供一个 alpha fixture。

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

- 三阶段评测流水线：Researcher 改进、Producer 执行、Judge 打分
- calibrate 命令测量同 run 分数波动并建议 noise_margin
- determinize 输出只读的确定性资产建议报告
- 凭据经 Varlock 与 1Password 加载，支持无凭据的确定性复现运行

## 适用场景

- 自动化迭代改进自己的 agent skill
- 对同一 skill 的多次评测结果做噪声校准
- 分析评测输出中可确定化的部分并生成报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: The harness evaluates a seed skill against project fixtures, asks a researcher model to improve the skill, then reru
> L48: The `baseline`, `calibrate`, `evaluate`, `smoke`, `research`, and `determinize` commands derive normal payload fiel

## 星数曲线

```mermaid
xychart-beta
    title "schalkneethling/skills-autoresearch-flue 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a370acc89c5a` · [字段定义](../../DATASET.md)*
