# rl-language/rlc

⭐ 63 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rl-language/rlc) · 个人维护

**为交互系统与 RL 环境设计的编译型语言**

Rulebook 是一个面向交互系统的编译型语言：按顺序编写回合步骤，程序在动作语句处等待输入，游戏客户端或训练循环可查询合法动作并提交下一步。除编译器外，通过 pip 包提供捆绑的训练工具，支持从源码构建与测试。文档包含语言教程、生成游戏接口、连接 Python 训练循环构建强化学习环境等起点路径。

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

- 编译型语言，动作语句处等待输入并校验合法动作
- 可生成游戏接口供客户端或训练循环调用
- 提供 rl_language_core 与 rl_language 等 pip 包及捆绑训练工具
- 支持从源码构建与测试

## 适用场景

- 用顺序回合语句编写游戏规则
- 构建强化学习环境并接入 Python 训练循环
- 为交互系统生成可供客户端调用的接口

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Rulebook is a compiled language for interactive systems. Write the steps of a turn in order. At each action statemen
> L8: |Train an agent|Build a reinforcement learning environment|Connect a Python training loop|

## 星数曲线

```mermaid
xychart-beta
    title "rl-language/rlc 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-16", "2027-01-01"]
    y-axis "stars" 61 --> 65
    line [64, 62, 63, 63]
```

2026-12-02 64 → 2027-01-01 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c512a2b2706e` · [字段定义](../../DATASET.md)*
