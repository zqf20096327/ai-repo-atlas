# mindspore-ai/mindspore

⭐ 4,747 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mindspore-ai/mindspore) · [官网](https://gitee.com/mindspore/mindspore) · 组织维护 · 中文 README

**面向移动/边缘/云的深度学习训练推理框架**

开源深度学习训练/推理框架，覆盖移动、边缘与云场景。基于源码变换（ST）实现自动微分，支持自动控制流微分与静态编译优化；自动并行功能将数据/模型/混合并行组合，自动选择算子切分策略。原生支持华为昇腾处理器，安装覆盖 Ascend/GPU CUDA/CPU 后端，提供 pip、源码编译、Docker 三种安装途径，并公布各版本维护阶段与 EOL 时间表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于源码变换（ST）的自动微分，支持静态编译优化
- 自动并行：自动选择最小成本的模型切分策略
- 多后端构建：华为昇腾、GPU CUDA 11.6、CPU
- pip / 源码编译 / Docker 三种安装方式

## 适用场景

- 在昇腾/GPU/CPU 环境训练与部署深度学习模型
- 分布式训练时让框架自动选择并行切分策略
- 面向移动、边缘、云多场景的模型推理部署

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: MindSpore is a new open source deep learning training/inference framework that
> L19: the data scientists and algorithmic engineers, native support for Huawei Ascend AI
> L51: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/mindspore 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 4725 --> 4749
    line [4730, 4727, 4728, 4729, 4728, 4727, 4729, 4730, 4731, 4733, 4734, 4737, 4742, 4745, 4747, 4747]
```

2026-11-25 4,730 → 2026-12-29 4,747（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `20d72c304605` · [字段定义](../../DATASET.md)*
