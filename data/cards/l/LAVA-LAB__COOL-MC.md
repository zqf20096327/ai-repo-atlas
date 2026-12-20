# LAVA-LAB/COOL-MC

⭐ 21 · Python · 推送 2026-12-19 · [GitHub](https://github.com/LAVA-LAB/COOL-MC) · 组织维护

**面向研究者的策略形式化验证与训练工具：检验策略是否满足规约**

COOL-MC 连接概率模型检测与数据驱动的策略学习：输入随机系统的形式化模型（PRISM 语言）、规约与训练好的策略，输出策略满足或违反规约的判定。支持行为克隆与强化学习两种训练途径，并提供可解释 AI、安全学习（shielding）、对抗攻击与鲁棒性验证、策略调试、量子机器学习策略验证及 LLM 决策验证等扩展方向。以 Docker 容器运行 Storm 模型检测器，通过 pip 安装的 Python 客户端或 Dev Container 内的 CLI 使用，实验记录写入 MLflow。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Storm 模型检测器验证策略是否满足 PCTL 等规约
- 支持行为克隆与强化学习两种策略训练方式
- 涵盖对抗攻击、shielding、策略调试、量子与 LLM 策略验证等扩展
- pip 客户端自动管理 Docker 容器与单任务队列

## 适用场景

- 验证强化学习训练的策略是否满足安全规约
- 在小模型上计算最优策略并克隆泛化到大系统
- 分析训练策略对对抗噪声的鲁棒性
- 通过 Storm API 远程执行模型检测而无需本地安装 Storm

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: At a high-level, COOL-MC takes a formal environment model of the stochastic system, a specification, and a trained p
> L40: Together, these capabilities make COOL-MC a comprehensive tool for training, verifying, explaining, debugging, and 
> L60: The easiest way to use COOL-MC is via the pip-installable Python client. It manages the Docker container automatica

## 星数曲线

```mermaid
xychart-beta
    title "LAVA-LAB/COOL-MC 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b0d38922f50d` · [字段定义](../../DATASET.md)*
