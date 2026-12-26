# wang8740/MAP

⭐ 14 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wang8740/MAP) · [官网](https://wang8740.github.io/MAP/) · 组织维护 · 中文 README

**多目标价值对齐工具包：设定目标并指导后训练**

面向语言模型后训练的对齐研究工具：用户为 helpfulness、harmlessness 等多个目标分别设定期望奖励约束，通过约束优化求解 lambda 系数组合多个奖励模型，并检验目标是否可行；包含 PPO/DPO 训练实现、可注册的自定义奖励模型框架、CLI 工具、GPU 设备自动检测及 PBS/SLURM 集群作业提交模板。提供 PyPI 包（alignmap，旧 API）与源码安装（开发版 API），附文档站点与 ICLR 2025 论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多目标约束优化求解奖励组合权重，冲突时报告不可行
- 内置 PPO 与 DPO 训练实现及可扩展奖励模型注册框架
- 支持 PBS/SLURM 集群作业提交模板
- 提供无 GPU 的合成数据示例（palette_demo.py）

## 适用场景

- 为模型后训练设定 helpfulness/safety 等多个目标并检验可行性
- 对 gpt2/llama-7b 等模型执行 PPO 对齐训练并提交集群作业
- 调研多目标对齐方向的近期论文

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L7: Can a language model give more useful answers while meeting a safety target? MAP lets you specify a target for each 
> L57: - **Core Alignment Algorithm**: Optimize lambda coefficients to combine multiple reward models based on target pale
> L59: - **Training Support**: Includes PPO and DPO implementations for model alignment

## 星数曲线

```mermaid
xychart-beta
    title "wang8740/MAP 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-24 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3516429ee88c` · [字段定义](../../DATASET.md)*
