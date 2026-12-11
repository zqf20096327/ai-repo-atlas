# lucidrains/streaming-deep-rl

⭐ 33 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/lucidrains/streaming-deep-rl) · 个人维护

**流式深度强化学习的开源实现与探索，供研究使用**

对阿尔伯塔大学提出的 Streaming Deep RL 方法（Streaming AC(λ)）的实现仓库，以 pip 包形式提供 StreamingACLambda 类，附 Cartpole 与 Lunar Lander 训练脚本。包含持续可塑性机制：SplitNorm 子空间归一化、稀疏可塑性储备重初始化、双亲表型蒸馏交叉（crossover_distill）与 AgentPool 单流自然选择机制。引用多篇相关论文，官方仓库另行给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 StreamingACLambda 的 pip 包实现
- 包含 crossover_distill 与 AgentPool 等持续学习机制
- 提供 Cartpole 与 Lunar Lander 训练脚本
- 附 13 篇相关论文的 BibTeX 引用

## 适用场景

- 复现流式深度强化学习论文实验
- 在经典控制环境（Cartpole/Lunar Lander）上训练持续学习智能体
- 研究持续可塑性机制的实现细节

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Explorations into the proposed Streaming Deep Reinforcement Learning, from University of Alberta.
> L24: from streaming_deep_rl import StreamingACLambda
> L30: Consolidate the current policy/value into `[0 : keep_dim]` with independent subspace normalization (`SplitNorm`), w

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/streaming-deep-rl 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-03", "2026-12-11"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-12 32 → 2026-12-11 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4700551fbcea` · [字段定义](../../DATASET.md)*
