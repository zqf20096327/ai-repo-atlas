# l0K1ngg/how-to-train-your-gpt-zh

⭐ 371 · Jupyter Notebook · MIT · 推送 2026-12-04 · [GitHub](https://github.com/l0K1ngg/how-to-train-your-gpt-zh) · [官网](https://space.bilibili.com/20607571) · 个人维护 · 中文 README

**从零手写 GPT 的中文版教程：12 章逐行讲解与实现**

raiyanyahya/how-to-train-your-gpt 的中文翻译仓库，正文与注释中文化、代码保持原样。内容为 12 章、7500+ 行的从零构建教程：BPE 分词、嵌入、RoPE、注意力、Transformer 块、完整模型、训练循环与推理引擎，架构按 LLaMA 3 风格实现，另配 28 篇专题讲解与每章 Jupyter 笔记本。面向仅有 Python 基础、无机器学习经验的读者。默认迷你配置可在 CPU 上数分钟跑完，GPT-2 规模配置需 GPU；提供 Colab 入口与国内镜像译注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 章正文 + 28 篇专题讲解 + 每章独立 Jupyter 笔记本
- 亲手实现 BPE 分词器到推理引擎，核心模型代码约 860 行且每行有注释
- 架构采用 LLaMA 3 风格技术栈（RoPE、RMSNorm、SwiGLU、pre-norm）
- 译注补充清华 PyPI 镜像与 HF_ENDPOINT 国内镜像设置

## 适用场景

- 想弄懂 ChatGPT 这类模型内部原理的 Python 开发者
- 从头实现一遍 Transformer 分词、注意力与训练循环
- 用小数据集在小配置机器上快速跑通模型训练流程

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L22: 这是一本 **12 章、7500 多行的交互式教程**，教你从零开始搭建、训练并运行一个现代语言模型。ChatGPT、Claude、LLaMA、Mistral 用的都是这一类架构。
> L26: 你不会只是「读」一遍 Transformer，而是**每一行都自己写**：分词器、嵌入、注意力、训练循环、推理引擎。每一行代码都有注释，说清楚它**做了什么**、**为什么要这样做**。
> L3: > **中文版说明**：本仓库是 raiyanyahya/how-to-train-your-gpt 的中文翻译，原作者 Raiyan Yahya，按 MIT 协议翻译发布。翻译基于原仓库 2026-10-26 的版本（`f3db8

## 星数曲线

```mermaid
xychart-beta
    title "l0K1ngg/how-to-train-your-gpt-zh 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 407
    line [8, 10, 371]
```

2026-12-03 8 → 2026-12-05 371（+363）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7d23e72076b0` · [字段定义](../../DATASET.md)*
