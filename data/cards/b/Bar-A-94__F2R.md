# Bar-A-94/F2R

⭐ 5 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Bar-A-94/F2R) · 个人维护

**F2R：让 LLM 多数投票在首个重复答案即停止的自适应采样库**

论文 First-to-Repeat Sampling（EACL 2027）的官方实现：逐个抽取 rollout，一旦某答案第二次出现即返回该答案，替代固定预算（32–64 次）的 self-consistency；提供 m-th repeat 扩展、Poisson 过程下的成本与一致性理论分析，以及在 15 个基准、8 个开源模型上复现对比实验的 CLI（generate/confidence/rank/evaluate）。以 Python 库形式提供，支持进程内 vLLM 后端或任意 OpenAI 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练无关的自适应多数投票：首个重复答案即停止，无阈值与超参数（m 为唯一可选参数）
- 提供期望成本与 P_2（两个 rollout 一致概率）的一维积分精确分析
- CLI 支持一次生成 64 rollouts 后对多种停止规则在同一池上重评分
- 支持进程内 vLLM 后端与任意 OpenAI 兼容服务器

## 适用场景

- 降低 self-consistency 推理的采样成本与延迟
- 在数学竞赛、知识问答、text-to-SQL 等基准上复现论文对比实验
- 从 Python 直接调用对单问题做自适应采样求解

## 场景标签

 · 领域:LLM 推理采样/研究

## 证据(README 行号)

> L12: > **First-to-repeat sampling (F2R)** draws rollouts one at a time and stops the moment some answer appears twice. N
> L113: ├── src/f2r/                    # Core library
> L155: f2r.f2r(["12", "7", "12"])                                   # ('12', 3): answer, rollouts used

## 星数曲线

```mermaid
xychart-beta
    title "Bar-A-94/F2R 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `385f6253a629` · [字段定义](../../DATASET.md)*
