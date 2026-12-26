# google-deepmind/gdm_robotics

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/google-deepmind/gdm_robotics) · 组织维护

**面向 Python 强化学习环境与策略的接口定义库**

Google DeepMind Robotics 发布的 Python 包，定义强化学习环境与策略的抽象接口：Environment、Policy、EpisodicLogger 三个抽象基类，以及一个可运行策略与环境交互并记录数据的 RunLoop 具体类。Environment 继承自 DeepMind dm_env 接口并提供类型支持；adapter 子包提供包装器，可将 dm_env 与 Gymnasium 环境转换为本接口。通过 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Environment/Policy/EpisodicLogger 三个抽象接口 + RunLoop 具体运行类
- 比 dm_env 更严格的类型规范（action_spec/timestep_spec）
- 提供 dm_env 与 Gymnasium 环境的适配包装器
- 支持 SIGINT 处理、reset options 等运行时定制

## 适用场景

- 统一接口封装 dm_env/Gymnasium 环境供策略调用
- 用 RunLoop 运行策略与环境交互并记录回合数据
- 为机器人 RL 项目定义环境与策略规范

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: This package describes a set of interfaces for Python reinforcement learning
> L9: * `gdm_robotics.runtime.RunLoop`: A concrete RunLoop class to run a policy against an environment and logging their 

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gdm_robotics 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-23", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `85ed62c7c00b` · [字段定义](../../DATASET.md)*
