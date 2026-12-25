# SJTU-DENG-Lab/LightningRL

⭐ 33 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/SJTU-DENG-Lab/LightningRL) · [官网](https://sjtu-deng-lab.github.io/LightningRL/) · 组织维护 · 中文 README

**用强化学习提升块状扩散 LLM 并行解码速度与质量的训练框架**

面向块状扩散大语言模型（dLLM）的后训练框架，基于 GRPO 提出三项改造：逐奖励解耦归一化、token 级 NLL 正则、TPF 感知过滤，同时优化生成速度与质量。论文为 ICML 2026，代码以 git clone + uv 安装，提供 SDAR-8B-b32 的 RL 训练与评测脚本、数据下载脚本及 YAML 配置说明。基准涵盖 GSM8K、MATH、MBPP、HumanEval。仅描述了对 SDAR 的后训练流程，其他基座模型的支持未在 README 中说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三项 GRPO 改造：逐奖励解耦归一化、token 级 NLL 正则、TPF 感知过滤
- 在 SDAR-8B（块大小 32）上达到平均 7.32 TPF、437.8 AUP、71.1% 平均准确率
- 单张 H100 上 GSM8K 达 336.0 TPS
- 提供训练/评测/数据下载脚本与 YAML 配置指引

## 适用场景

- 对块状扩散 LLM 做速度-质量联合优化的 RL 后训练
- 在数学与代码基准上评测并行解码策略
- 复现论文中的 TPF/AUP/准确率对比实验

## 场景标签

`强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L28: We propose **LightningRL**, a reinforcement learning framework that breaks the accuracy–parallelism trade-off of bl
> L39: We advocate a post-training approach for pre-trained block-wise dLLMs that directly optimizes the speed–quality fro
> L69: ### Installation

## 星数曲线

```mermaid
xychart-beta
    title "SJTU-DENG-Lab/LightningRL 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-26 33 → 2026-12-25 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2a6934073c79` · [字段定义](../../DATASET.md)*
