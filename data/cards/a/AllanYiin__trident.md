# AllanYiin/trident

⭐ 69 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AllanYiin/trident) · 个人维护 · 中文 README

**统一 PyTorch 与 TensorFlow 开发体验的深度学习 API**

Trident 是构建在 PyTorch 与 TensorFlow（纯 Eager 模式，无 Keras 依赖）之上的深度学习动态计算图 API，让同一份代码（自称超过 99% 相同）可在两种后端运行。功能覆盖计算机视觉、自然语言理解与强化学习，提供统一的网络结构声明、训练计划（Training Plan）流程控制、数据访问与增强，自动处理 CHW/HWC 张量方向差异。新版本加入 Keras/PyTorch 模型接入、MLFlow 支持、LLM 训练可选扩展（SFT/LoRA/DPO 等）。通过 PyPI 安装，用环境变量选择后端。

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

- 同一代码可在 PyTorch 与 TensorFlow 双后端运行，自动转置张量方向（CHW/HWC）
- Training Plan 积木式训练流程控制与内建可视化、评估函数
- 内置 Ranger/Lars/RangerLars/AdaBelief/LAMB 等优化器与 gradient centralization
- 可选 llm 扩展提供 SFT/LoRA/DPO 等训练流程与 Hugging Face 导出

## 适用场景

- 用一套代码同时维护 PyTorch 与 TensorFlow 的模型训练
- 快速搭建图像分类、自编码器等 CV 与 NLP 任务
- 需要在训练流程中灵活插入评估与可视化的开发者

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L8: **Trident** is a deep learning dynamic calculation graph api based on PyTorch and TensorFlow (pure Eager mode, no Ke
> L18: - Integrated Pytorch and Tensorflow experience (from ops operation, neural network structure announcement, loss fun
> L90: pip install tridentx  --upgrade

## 星数曲线

```mermaid
xychart-beta
    title "AllanYiin/trident 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-12-03 69 → 2027-01-02 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49eef8b51118` · [字段定义](../../DATASET.md)*
