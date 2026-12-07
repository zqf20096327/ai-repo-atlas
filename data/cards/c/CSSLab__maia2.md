# CSSLab/maia2

⭐ 165 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CSSLab/maia2) · [官网](https://www.maiachess.com/) · 组织维护

**跨 Elo 水平预测人类走棋的统一国际象棋模型**

Maia-2 是一个技能感知的国际象棋模型，输入棋盘局面与对局双方 Elo 等级分，预测人类走法与对局结果，覆盖 Rapid 与 Blitz 两种时间制。仓库为 NeurIPS 2024 论文的官方实现，以 Python 包形式提供 PyPI 安装，支持预训练模型加载推理与基于 Lichess 数据库 PGN 档案的自定义训练，附带论文测试集与可解释性工具指引。README 注明新项目建议改用 Maia-3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Rapid/Blitz 提供预训练模型，跨 Elo 等级分预测人类走法与结果
- 支持批量推理与逐局面推理，输出白方视角期望得分
- 提供基于 Lichess 月度 PGN 档案的完整训练流程与断点恢复
- 配套技能自适应仓库，提取中间激活并训练 172 个棋类概念的探针

## 适用场景

- 研究人类与 AI 对齐时模拟不同水平的棋手走法
- 分析棋局中某等级分玩家的期望结果
- 复现论文测试集上的模型评估
- 在 Lichess 数据上训练自定义等级分感知模型

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: Maia-2 is a unified, skill-aware chess model for predicting human moves and
> L22: the NeurIPS 2024 paper
> L28: Maia-2 supports Python 3.10–3.12 and runs on CUDA, Apple MPS, or CPU.

## 星数曲线

```mermaid
xychart-beta
    title "CSSLab/maia2 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-05", "2026-12-07"]
    y-axis "stars" 159 --> 166
    line [160, 162, 163, 162, 163, 164, 165, 165]
```

2026-11-07 160 → 2026-12-07 165（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `56f269898c05` · [字段定义](../../DATASET.md)*
