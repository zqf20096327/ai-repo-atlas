# AllanYiin/trident

⭐ 69 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/AllanYiin/trident) · 个人维护 · 中文 README

**统一 PyTorch 与 TensorFlow 开发体验的深度学习 API**

Trident 是构建在 PyTorch 与 TensorFlow（纯 Eager 模式，无 Keras 依赖）之上的深度学习动态计算图 API，同一份代码（超 99% 相同）可在两种后端运行。功能覆盖机器视觉、自然语言与强化学习，提供统一的网络结构声明、训练流程控制（Training Plan）、数据访问与增强、可视化与评估函数，内置 Ranger、AdaBelief 等优化器。通过环境变量选择后端，从 PyPI 安装，另提供 LLM 可选扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一代码跨 PyTorch（CHW）与 TensorFlow（HWC）后端运行，自动转置张量方向
- block 组件集成卷积、正则化、激活、Dropout 等多层功能，Autopad 自动计算 padding
- Training Plan 以 fluent style 灵活编排训练流程，支持 Tensorboard 与 MLFlow
- 可选 llm 扩展提供 SFT/LoRA/DPO/GRPO 等预训练流程与 Hugging Face 导出

## 适用场景

- 用一套代码在 PyTorch 和 TensorFlow 间切换后端做深度学习实验
- 搭建图像分类、文本序列、GAN 等模型的训练流程
- 需要一个 API 统一管理优化器、数据增强与训练计划

## 场景标签

 · 领域:深度学习开发工具

## 证据(README 行号)

> L8: **Trident** is a deep learning dynamic calculation graph api based on PyTorch and TensorFlow (pure Eager mode, no Ke
> L86: pip install tridentx  --upgrade
> L93: os.environ['TRIDENT_BACKEND'] = 'pytorch'

## 星数曲线

```mermaid
xychart-beta
    title "AllanYiin/trident 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-11-07 69 → 2026-12-07 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aa59ed58b687` · [字段定义](../../DATASET.md)*
