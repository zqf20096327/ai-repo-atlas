# lucidrains/env-ssl-wrapper

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lucidrains/env-ssl-wrapper) · 个人维护

**将各类仿真器环境包装为统一 torch 接口的强化学习封装库**

针对强化学习/自监督学习研究的环境包装库：一行调用即可将 mujoco warp、isaac sim、pybullet、gymnasium、pufferlib、dm_control、robosuite 等仿真器环境转换为 torch-native 统一接口。提供标准封装以及可组合的单项封装：状态 EMA 记忆追踪、基于 Welford 统计的状态归一化（支持 live/deferred/frozen 更新模式与 torchrun 分布式全局统计合并）、开环动作分块（含逐步 trace 与 critic 侧滑窗工具），并附带 PPO 基准脚本。pip 安装，面向强化学习研究者。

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

- 一行将 7 种仿真器环境转为统一 torch-native 接口
- 状态归一化支持 live/deferred/frozen 模式与 torchrun 分布式统计 all-reduce
- 开环动作分块：早停保护、折扣聚合、逐步 trace 与 make_action_chunks critic 滑窗工具
- compose_env 支持按需组合各封装

## 适用场景

- 在多个仿真器间复用同一套强化学习训练代码
- POMDP 环境下用 EMA 记忆追踪补充状态表示
- 动作分块方法（如 chunk 级 critic）的训练与环境时序压缩
- 分布式 rollout 中合并各 rank 的归一化统计

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: One line turns any simulator's environment — mujoco warp, isaac sim, pybullet, gymnasium, pufferlib, dm_control, rob
> L31: ## Research Wrappers

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/env-ssl-wrapper 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5fc1828ca7a3` · [字段定义](../../DATASET.md)*
