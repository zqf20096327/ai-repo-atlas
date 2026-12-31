# zjunlp/ReCode

⭐ 26 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zjunlp/ReCode) · 组织维护 · 中文 README

**用强化学习更新代码 LLM 的过时 API 知识的研究框架**

面向 AAAI 2026 论文 ReCode 的官方实现：针对 LLM 因训练数据滞后而无法适配外部库 API 更新的问题，提供基于规则的强化学习框架（GRPO 与 DAPO 两种训练路径），模拟程序员适应 API 变更的方式更新模型知识。附带从 Hugging Face 下载的数据集（含依赖库、新旧版本、更新说明与新旧代码六个字段），训练脚本基于 trl 与 verl 构建。使用需自行创建 conda 环境并填写训练脚本配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GRPO 与 DAPO 两条强化学习训练路径及脚本
- 数据集发布于 Hugging Face，含六个结构化字段
- 代码基于 trl 与 verl 构建

## 适用场景

- 复现论文中代码 API 知识编辑的实验
- 让模型适配外部库新版本 API 的研究
- 在自定义 API 更新数据上做 GRPO/DAPO 训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L14: Large Language Models (LLMs) exhibit remarkable code generation capabilities but falter when adapting to frequent u
> L52: For GRPO training, we provide the script located at `scripts/grpo.sh`. Before using it, simply fill in the necessar
> L85: Our code is build on trl and verl. Thanks to their great works!

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/ReCode 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-30 26 → 2026-12-31 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `11c0b85607bc` · [字段定义](../../DATASET.md)*
