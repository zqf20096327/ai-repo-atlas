# ghaiszaher/Foggy-CycleGAN

⭐ 82 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/ghaiszaher/Foggy-CycleGAN) · [官网](http://ghaiszaher.me/Foggy-CycleGAN/) · 个人维护

**用修改版 CycleGAN 为清晰图像合成雾效的研究实现**

Debrecen 大学计算机硕士论文《Simulating Weather Conditions on Digital Images》的实现，使用修改的 CycleGAN 模型在清晰图像上合成雾。源码以 GPL-3.0 发布，用 Poetry 管理 Python 3.11.5–3.13 环境，随仓库提供可在 Colab 打开的 Jupyter Notebook。2024 年 11 月因旧预训练权重不兼容新版 Keras/TensorFlow 而重新训练，发布多组不同配置参数的权重供下载，渲染训练用模型图需系统安装 Graphviz。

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

- 修改版 CycleGAN 在清晰图像上合成雾
- 提供多组 2024 年重训预训练权重（不同配置与训练轮数）
- Jupyter Notebook 可在 Colab 打开运行
- 含 CPU 冒烟测试（unittest）

## 适用场景

- 为图像数据集生成雾天版本
- 复现或研究雾合成 GAN 的训练配置
- 对比不同模型配置参数的合成效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: This project is the implementation for my Computer Science MSc thesis in the University of Debrecen.
> L40: As legacy pre-trained models are no longer compatible with newer Keras/Tensorflow versions, I have retrained the mo

## 星数曲线

```mermaid
xychart-beta
    title "ghaiszaher/Foggy-CycleGAN 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 81 --> 83
    line [82, 82]
```

2026-12-12 82 → 2026-12-20 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `013f2ec9d2d1` · [字段定义](../../DATASET.md)*
