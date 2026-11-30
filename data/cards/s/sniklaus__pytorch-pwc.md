# sniklaus/pytorch-pwc

⭐ 660 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/pytorch-pwc) · 个人维护

**研究者用 PyTorch 复现 PWC-Net 光流估计模型**

PWC-Net 光流估计网络的个人 PyTorch 复现，通过使用官方 Caffe 版本的权重使性能与 Caffe 原版一致。提供 run.py 脚本对用户自己的图像对运行推理，输出 .flo 光流文件，支持 default 等两个模型选择。作者声明无法保证复现完全正确，但在其测试样例中与 Caffe 实现结果一致。模型遵循原作者许可，仅限非商业 share-alike 用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利用官方 Caffe 权重复现 PWC-Net 性能
- 提供 run.py 命令行对图像对运行光流推理
- 输出 .flo 格式光流文件
- 作者另提供 pytorch-unflow、pytorch-spynet、pytorch-liteflownet 等光流实现

## 适用场景

- 对两张图像估计光流并输出 .flo 文件
- 在 PyTorch 环境中运行 PWC-Net 推理
- 计算机视觉研究中作为光流模块使用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a personal reimplementation of PWC-Net [1] using PyTorch. Should you be making use of this work, please cite
> L11: The authors of PWC-Net are thankfully already providing a reference implementation in PyTorch. However, its initial
> L19: python run.py --model default --one ./images/one.png --two ./images/two.png --out ./out.flo

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/pytorch-pwc 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-30"]
    y-axis "stars" 659 --> 662
    line [661, 660, 660]
```

2026-11-16 661 → 2026-11-30 660（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6c5a8c445dab` · [字段定义](../../DATASET.md)*
