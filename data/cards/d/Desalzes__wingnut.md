# Desalzes/wingnut

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Desalzes/wingnut) · 个人维护

**开源硬件基准：用 AI agent 探索低成本计算架构**

Wingnut 是一个开源硬件研究项目，将三方向（可重构 LUT/DSP 结构、内存高效本地 AI 推理、256 位数学加速器）的具体硬件瓶颈封装为 Challenge Capsules 基准任务。贡献者把 AI 编码 agent 指向 capsule，由 agent 生成电路或调度策略并提交 PR；自动化形式等价与 holdout 验证器在一秒内打分，超过当前冠军 2% 以上的合并 PR 记入排行榜。评分仅支持 Linux x86_64/aarch64，依赖 Python 3.11+ 标准库，无需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三个方向的 Challenge Capsules 基准（CAP-001..CAP-003）
- 自动化形式等价与 holdout 验证器对每个 PR 秒级评分
- Python 3.11+ 标准库零安装，linux 平台带内核 syscall 过滤沙箱
- 合并 PR 按 ≥2% 提升计入 LEADERBOARD.md 排行榜

## 适用场景

- 用闲置的 AI 编码 agent 额度搜索更优的电路或调度策略
- 为硬件架构研究提交可被形式验证的解法
- 查阅已证伪/已证实的实验结论以指导架构假设

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: Instead of asking contributors to write speculative design docs, Wingnut packages concrete hardware and systems bot
> L72: - **Asymmetric Search vs. Formal Proof (`NP`-Style Discovery)**: Your highest-value role is **exploratory structura

## 星数曲线

```mermaid
xychart-beta
    title "Desalzes/wingnut 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `28c647e5a8fc` · [字段定义](../../DATASET.md)*
