# lucidrains/vit-pytorch

⭐ 25,608 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lucidrains/vit-pytorch) · 个人维护

**研究者的 Vision Transformer 及其变体的 PyTorch 实现库**

以 PyTorch 实现 Vision Transformer 图像分类架构，并通过 import 提供论文复现的多种 ViT 变体：SimpleViT、NaViT（多分辨率序列打包训练）、可蒸馏 ViT、DeepViT、CaiT、CCT、CrossViT、MaxViT、MobileViT 等数十种。每个变体附构造参数说明与示例代码，供研究者阅读与实验使用；不含预训练权重，需要预训练模型的读者被指向另一个仓库。通过 pip 安装，依赖 PyTorch。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 4.8 天,年发版 24,28 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 安装:pypi 包 `vit-pytorch` 月下载 910,233

## 能力要点

- 提供 ViT 原始架构与数十种论文变体的 PyTorch 实现
- NaViT 支持多分辨率图像打包训练与嵌套张量路径
- 提供从卷积网络（如 ResNet50）向 ViT 蒸馏的 DistillableViT 接口
- pip install vit-pytorch 一行安装

## 适用场景

- 为图像分类实验搭建并训练 ViT 及其变体
- 按论文复现新的 vision transformer 架构
- 将 ResNet 教师网络蒸馏为小型 ViT

## 场景标签

 · 领域:计算机视觉/深度学习模型实现

## 证据(README 行号)

> L7: Implementation of Vision Transformer, a simple way to achieve SOTA in vision classification with only a single trans
> L20: $ pip install vit-pytorch
> L57: ## Simple ViT

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/vit-pytorch 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 25591 --> 25609
    line [25595, 25596, 25598, 25600, 25601, 25602, 25599, 25593, 25595, 25592, 25595, 25597, 25601, 25604, 25606, 25605, 25604, 25600, 25601, 25600, 25604, 25606, 25608]
```

2026-11-27 25,595 → 2026-12-26 25,608（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3894b74d685e` · [字段定义](../../DATASET.md)*
