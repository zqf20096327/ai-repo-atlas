# Spatia-AI/Spatia

⭐ 5 · C · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Spatia-AI/Spatia) · [官网](https://spatia-ai.github.io/Spatia/) · 个人维护

**从零用 C 写的收缩映射语言模型：训练与评分工具集**

用纯 C 从零实现的语言模型：以 Banach 不动点定理为基础的门控循环网络，每步状态更新都是收缩映射（W_j 范数上限 0.9），使状态依赖文本而非初始点且梯度不发散。代码完整可训练，权重初始为空（Spatia vacua），可在任意文本与任意计算机上训练。构建产物包括分词器 lm-tok、训练器 lm-train、评分器 lm-eval、温度缩放 lm-scale 与 8/16 位量化 lm-pack，另有 desktop 窗口程序；支持 OpenMP 多线程、float32、CUDA 训练与 BPE 分词、持续训练（从旧权重继续学新文本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Banach 不动点定理的收缩状态更新（W_j 范数 ≤0.9）
- lm-pack 输出 8/16 位量化模型，lm-eval 支持连续缓存评分
- make cuda 在 NVIDIA 卡上训练与评分（需 nvcc 与 cuBLAS）
- 支持从旧权重继续训练并合并新旧文本

## 适用场景

- 在自己的文本语料上从零训练一个语言模型
- 在任意计算机上按内存选择模型规模进行训练
- 对训练出的模型做量化打包与困惑度评分

## 场景标签

`模型量化` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Spatia is a language model written from scratch in C. It is a gated recurrent network in which every step of the sta
> L99: make gives lib/libspatia.a, bin/lm-tok, bin/lm-train, bin/lm-eval, bin/lm-scale and bin/lm-pack, and make -C deskto
> L104: - make cuda builds everything with REAL=float and also bin/lm-train-cuda and bin/lm-eval-cuda, which train and sco

## 星数曲线

```mermaid
xychart-beta
    title "Spatia-AI/Spatia 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a51408632986` · [字段定义](../../DATASET.md)*
