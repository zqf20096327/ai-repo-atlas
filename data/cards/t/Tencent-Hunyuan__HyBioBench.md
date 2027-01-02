# Tencent-Hunyuan/HyBioBench

⭐ 51 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Tencent-Hunyuan/HyBioBench) · [官网](https://hy.tencent.com/research/hybiobench) · 组织维护 · 中文 README

**评测 AI Agent 解决真实生命科学科研任务的基准（19 项任务）**

腾讯混元与腾讯 AI for Life Sciences Lab 联合发布的 agent 基准：从实验室科学家的日常研究抽取 19 个任务，分端到端科研（13 项）与专项任务（6 项）两条赛道，覆盖微生物基因组、单细胞与空间组学、蛋白质结构、遗传变异与临床、药物分子建模五个领域。任务以开源 Harbor 格式打包，agent 在隔离容器内从原始实验数据出发自主建模并输出预测；17 个可复现任务附带 Dockerfile、专家参考实现与 verifier 脚本，通过阈值冻结与多指标门槛保证可复现评分。两个临床专项任务因第三方数据许可仅内部保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 项任务来自五个生命科学领域的真实科研场景
- 任务采用开源 Harbor 格式，附带参考实现与 verifier 评分脚本
- 通过阈值（R-2σ）在正式评测前冻结，主指标与生物学子指标需同时达标
- 7 个前沿模型在统一 Claude Code harness 下各跑 5 次独立评测

## 适用场景

- 评测我的 agent 在端到端生命科学任务上的能力
- 复现专家参考解并对比自建模型的预测结果
- 构建可复现的领域任务容器用于 agent 评估

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **HyBioBench** is an agent benchmark developed jointly by **Tencent Hy** and **Tencent AI for Life Sciences Lab** to
> L11: Biology operates across a tightly coupled hierarchy of scales—from organismal systems, organs, and tissues down to 
> L17: - **End-to-End Research (13 tasks):** Each task mirrors a complete research project. Every task is anchored to an i

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/HyBioBench 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 26 --> 53
    line [28, 32, 36, 37, 38, 40, 43, 44, 46, 47, 48, 51, 51]
```

2026-12-03 28 → 2027-01-02 51（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `357c52fa7a9b` · [字段定义](../../DATASET.md)*
