# Minakanmi-Yuki/GraRe

⭐ 14 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Minakanmi-Yuki/GraRe) · [官网](https://minakanmi-yuki.github.io/GraRe/) · 组织维护 · 中文 README

**给科研人员的冻结 6-DoF 抓取检测器即插即用候选重排序模型**

GraRe 是 AAAI 2027 论文的开源实现（MIT 许可），对五个冻结的 6-DoF 抓取检测器输出候选按学习到的质量分数重排序：从候选属性、壳层分层局部几何与物体上下文提取特征，经 FiLM 条件化与 Transformer 融合预测质量，再与检测器置信度做 Score Fusion。提供 conda 环境安装、检测器候选生成与 CUDA 扩展编译脚本、训练/评测与 Open3D 可视化 demo；需下载 GraspNet-1Billion 数据集及各检测器 checkpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对五个冻结检测器（GraspNet-Baseline/SBG/EconomicGrasp/HGGD/RNGNet）即插即用重排序
- Transformer 融合候选属性、局部几何、物体上下文三类特征预测抓取质量
- 提供 grare-dump/grare-feature/grare-run/grare-demo 全流程 CLI 与官方 AP 评测
- 模型与数据集发布在 Hugging Face，支持直接拉取已发布 checkpoint 与特征

## 适用场景

- 在 GraspNet-1Billion 上复现论文的重排序实验与 AP 评测
- 机器人抓取研究中提升已有检测器的候选排序而不改动检测器
- 用 Open3D 交互窗口对比检测器原始分数与重排序分数

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L28: parameters and grasp candidates unchanged. We propose GraRe, which estimates
> L43: **Overview of GraRe.** (a) A frozen detector generates grasp candidates.
> L196: grare-run --config configs/gn_realsense.yaml

## 星数曲线

```mermaid
xychart-beta
    title "Minakanmi-Yuki/GraRe 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-25 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `671c3cc038f3` · [字段定义](../../DATASET.md)*
