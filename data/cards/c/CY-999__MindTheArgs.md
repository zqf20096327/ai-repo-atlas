# CY-999/MindTheArgs

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/CY-999/MindTheArgs) · 个人维护 · 中文 README

**研究代码库：让 LLM 智能体学会何时调用工具、何时追问**

MindTheArgs 是一项关于可靠工具调用的研究实现，包含两个方法：DA-GRPO 将「是否调用」纳入强化学习的组内信用分配，CAD 通过反事实请求对训练判别器，在缺参时生成定向追问。基于 Qwen3.5-4B 与 LoRA 训练，在 When2Call、BFCL 等基准上给出主实验、消融与泛化结果。提供公开判分逻辑、逐题标签与离线复算入口，依赖 Python 3.13，重建输入或跑实验需 uv 安装依赖。面向工具调用/智能体后训练方向的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DA-GRPO：对暂缓执行的非调用行为给出决策奖励与分量优势估计
- CAD：单 Token 动作监督 + 校准阈值（≈2.86）的选择性追问介入
- When2Call 309 对留出请求上 DA-PDA 从 1.29% 到 66.02%
- 公开数据构建、训练、评测与绘图源码，支持离线复算判分

## 适用场景

- 复现工具调用后训练实验与评测结果
- 研究缺参场景下调用与追问的决策训练方法
- 在自有智能体上接入判别器减少缺参误调用

## 场景标签

`模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L17: **MindTheArgs** 研究两个相互关联的决策。**Decision-Aware GRPO（DA-GRPO）** 让执行策略在强化学习中学会何时暂缓调用。**Counterfactual Action Discrimina
> L185: 使用 Python 3.13 和标准库即可离线复算公开结果。重建输入或运行实验可通过 `uv sync --locked` 安装依赖，参见数据构建、策略训练、CAD 训练、评测与绘图源码。
> L213: 感谢 System 1 Agents 提供跨领域请求，以及 Gorilla / BFCL 团队公开工具调用基准与检查器。代码采用 Apache-2.0 许可，上游代码修改、数据版本及字体授权见 NOTICE。

## 星数曲线

```mermaid
xychart-beta
    title "CY-999/MindTheArgs 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `830851625a80` · [字段定义](../../DATASET.md)*
