# lizhuofan-curry/Transformer

⭐ 4 · Python · 推送 2026-12-13 · [GitHub](https://github.com/lizhuofan-curry/Transformer) · 个人维护 · 中文 README

**从零手写 Transformer 并精读奠基论文的系统学习仓库**

面向深度学习学习者的教学仓库：用纯 PyTorch 手写经典 Transformer 各组件，提供 16 篇原理笔记（notes/00~15）、12 个可独立运行脚本与 3 个核心模块，以《唐诗三百首》1519 对诗句构建训练闭环并演示 Top-p 对诗；另附 7 篇 arXiv 原论文的高清图表与逐行源码对照精读，并梳理到现代 LLM（RoPE、FlashAttention、GQA、SwiGLU 等）的演进脉络。运行用 uv 管理环境，Python >= 3.12，CPU/Apple Silicon/NVIDIA GPU 均可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 篇维度级原理笔记覆盖 Embedding 到模型总装
- 12 个独立可运行脚本 + 3 个核心模块
- 《唐诗三百首》真实语料训练闭环与 Top-p 对诗演示
- 7 篇 arXiv 奠基论文图解精读并与源码逐行对照

## 适用场景

- 系统学习 Transformer 各组件的数学推导与张量维度流转
- 通过手写实现和真实语料训练巩固深度学习基础
- 查阅 Attention/RoPE/FlashAttention 等论文的图解笔记

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L14: 本仓库专注于 **经典 Transformer 底层原理、核心组件 PyTorch 手写实现与奠基论文精读**。不同于直接调库跑通 Demo，这里把每一步的 **直觉类比、数学推导、张量维度流转、工程防踩坑 Q&A 以及通往现代大
> L16: - **16 篇体系化原理笔记**（`notes/00 ~ 15`）：从 Embedding 一路讲透完整模型总装、训练工程与解码策略；
> L46: ## 📑 二、经典论文精读（Paper Notes）

## 星数曲线

```mermaid
xychart-beta
    title "lizhuofan-curry/Transformer 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5df8db54fa77` · [字段定义](../../DATASET.md)*
