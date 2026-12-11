# Jove-Zhen/HARP

⭐ 3 · Python · 推送 2026-12-08 · [GitHub](https://github.com/Jove-Zhen/HARP) · 个人维护

**面向研究者的免训练 LLM 多 Agent 推荐框架实现**

HARP（NeurIPS 2026 论文）的代码实现：将 LLM 推荐建模为用户 Agent 与物品 Agent 之间的通信过程，分 Build/Transmit/Understand/Sync 四阶段，在冻结的 LLM 骨干上增加三个算子，无需训练。提供 YAML 数据集配置、InstructRec 四个基准数据的下载与转换脚本、按数据集划分的运行脚本，输出 Hit@K/NDCG@K 指标与逐例评估轨迹。面向复现论文或研究 LLM 推荐的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练：在冻结 LLM 骨干上增加双画像、画像级同质性重加权、反思式画像更新三个算子
- 物品画像由确定性规则提取，用户画像由一次 LLM 调用生成
- 内置 InstructRec 四基准（Yelp/Books/Goodreads/MovieTV）的数据转换与运行脚本
- 输出 Hit@K 与 NDCG@K 指标、逐例评估轨迹及画像更新轨迹

## 适用场景

- 复现论文中 LLM-based 推荐的实验结果
- 在 InstructRec 基准上研究免训练多 Agent 推荐方法
- 分析用户画像的构建与反思更新过程

## 场景标签

`多智能体` `推荐系统` · 领域:Agent 开发

## 证据(README 行号)

> L7: HARP views LLM-based recommendation as a communication process between a user agent and item agents, in four stages:
> L26: We use the four InstructRec benchmarks released with iAgent: **Yelp** (local businesses), **Books**, **Goodreads** 

## 星数曲线

```mermaid
xychart-beta
    title "Jove-Zhen/HARP 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7a56ab2de685` · [字段定义](../../DATASET.md)*
