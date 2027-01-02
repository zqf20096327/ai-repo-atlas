# iBz-04/vitch

⭐ 11 · Rust · MIT · 推送 2026-05-24 · [GitHub](https://github.com/iBz-04/vitch) · [官网](https://crates.io/crates/vit_tch) · 个人维护

**Rust 开发者在 LibTorch 上构建 ViT 视觉 Transformer 模型**

基于 tch（LibTorch 的 Rust 绑定）的 Rust crate，用于构建和实验 ViT 风格的图像、视频、序列与自监督 transformer 模型。提供类型化配置、可复用的模型结构体、运行示例与形状测试；文档以图文与数学公式讲解 patch 划分、位置嵌入、自注意力、多头注意力等原理，并收录 CaiT/CvT/MAE/DINO/NaViT 等 30 余种变体架构。面向研究原型与 Rust 深度学习项目。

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

- 实现 30 余种 ViT 变体：CaiT、CvT、LeViT、MAE、DINO、ViViT、NaViT 等
- 支持图像、1D/3D 序列与视频输入的 ViT 模型族
- 提供类型化配置、可复用模型结构体、运行示例与形状测试
- 以 LibTorch 的 Rust 绑定 tch 为后端

## 适用场景

- 在 Rust 项目中搭建 ViT 做图像分类原型
- 实验自监督预训练方法（MAE/SimMIM/DINO）
- 研究对比不同视觉 Transformer 架构的机制差异

## 场景标签

 · 领域:深度学习/计算机视觉

## 证据(README 行号)

> L3: Vision Transformer models in Rust, built with [`tch`], the Rust bindings for LibTorch.
> L5: This crate is for building and experimenting with ViT-style image, video, sequence, and self-supervised transformer 

## 星数曲线

```mermaid
xychart-beta
    title "iBz-04/vitch 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `70bfd8e26749` · [字段定义](../../DATASET.md)*
