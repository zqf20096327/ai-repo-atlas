# sniklaus/pytorch-spynet

⭐ 340 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/pytorch-spynet) · 个人维护

**SPyNet 光流估计的 PyTorch 复现实现**

对 SPyNet（基于空间金字塔网络的光流估计）的 PyTorch 复现，由个人维护。提供 run.py 脚本，输入一对图像生成 .flo 光流文件，支持多种预训练模型（如 sintel-final）。作者声明无法保证复现完全正确，但示例结果与原作者实现一致。模型仅限非商业与科学研究用途，需引用原始论文并注明本实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行 run.py 对一对图像进行光流估计并输出 .flo 文件
- 提供多种可选模型（如 sintel-final）
- 附原始论文与引用条目

## 适用场景

- 对一对图像估计光流
- 计算机视觉研究中复现 SPyNet 结果
- 作为其他任务的预处理模块使用

## 场景标签

 · 领域:计算机视觉/光流估计

## 证据(README 行号)

> L2: This is a personal reimplementation of SPyNet [1] using PyTorch. Should you be making use of this work, please cite 
> L11: To run it on your own pair of images, use the following command. You can choose between various models, please make
> L14: python run.py --model sintel-final --one ./images/one.png --two ./images/two.png --out ./out.flo

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/pytorch-spynet 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 339 --> 341
    line [340, 340]
```

2026-11-29 340 → 2026-12-08 340（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1e2495efbd52` · [字段定义](../../DATASET.md)*
