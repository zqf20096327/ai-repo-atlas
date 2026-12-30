# Neuramorphic/neuratron-x

⭐ 3 · TeX · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Neuramorphic/neuratron-x) · 组织维护

**线性注意力语言模型整数移位加法门控的论文配套代码与结果**

论文《NeuraTron X: Linear-Attention Language Models with Integer Shift-and-Add Gates》的配套仓库，包含模型与训练代码、全部运行的原始结果文件、预注册笔记及 LaTeX 源。核心机制是将 Kimi Delta Attention 的遗忘门限制在固定点数据路径可一步移位/减法完成的 23 个取值，写强度限制为 1/16 的倍数，并用截断直通估计器训练；提供脚本从 results/ 重新生成论文全部图表与数字并做一致性校验。复现训练需 GPU 与指定依赖版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整数门控限定取值集，经移位/减法在固定点数据路径上实现
- 无 GPU 的一分钟脚本可复现论文全部图表与数字
- 提供运行日志、逐种子结果与带哈希校验的预注册笔记
- 同一门控方法迁移到 Gated DeltaNet-2 并附对照运行

## 适用场景

- 核验论文报告的数字与图表
- 在 GPU 上复现 500M/2B token 对比实验
- 研究固定点/整数算术门控在注意力层的实现

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Code, logs and results for the paper *NeuraTron X: Linear-Attention Language Models with Integer Shift-and-Add Gates
> L5: The forget gate of a Kimi Delta Attention layer is restricted, from the first training step, to 23 values that a fix


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e2dcf37d17b4` · [字段定义](../../DATASET.md)*
