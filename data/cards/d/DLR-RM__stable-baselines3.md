# DLR-RM/stable-baselines3

⭐ 14,157 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DLR-RM/stable-baselines3) · [官网](https://stable-baselines3.readthedocs.io) · 组织维护

**强化学习算法的 PyTorch 可靠实现库，供研究者复用与对比**

Stable-Baselines3 提供 A2C、PPO、DQN、SAC、TD3 等强化学习算法的 PyTorch 实现，统一接口支持自定义环境、自定义策略、Dict 观测空间、Tensorboard 日志与回调机制。面向研究者与工业用户，用作新算法的基线和复现工具，也供初学者使用。要求使用者具备强化学习基础，Python 3.11+ 且依赖 PyTorch >= 2.8。配套 SB3-Contrib（实验性算法）、SBX（Jax 版）与 RL Zoo 训练框架。官方声明不提供技术支持与咨询服务。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 4.7 天,年发版 3,163 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `stable-baselines3` 月下载 706,843

## 能力要点

- 提供 17 种 RL 算法实现（含 SB3 Contrib 与 SBX 仓库）
- 统一接口，支持自定义环境、策略与回调，兼容 Gymnasium
- sklearn 风格 API，一行代码训练模型
- 集成 Weights & Biases 实验追踪与 Hugging Face 模型分享

## 适用场景

- 为新的强化学习算法提供对比基线
- 在自定义环境中训练和评估 RL 智能体
- 机器人或游戏环境中的策略训练实验
- 复现与改进已发表的 RL 研究结果

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: Stable Baselines3 (SB3) is a set of reliable implementations of reinforcement learning algorithms in PyTorch. It is 
> L11: These algorithms will make it easier for the research community and industry to replicate, refine, and identify new
> L172: |PPO|:x:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|

## 星数曲线

```mermaid
xychart-beta
    title "DLR-RM/stable-baselines3 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14038 --> 14167
    line [14048, 14052, 14063, 14070, 14073, 14085, 14092, 14101, 14105, 14107, 14110, 14112, 14114, 14118, 14120, 14123, 14126, 14128, 14131, 14137, 14139, 14141, 14150, 14149, 14152, 14157]
```

2026-11-26 14,048 → 2026-12-25 14,157（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `bc1c8d8870a8` · [字段定义](../../DATASET.md)*
