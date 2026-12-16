# sniklaus/sepconv-slomo

⭐ 1,017 · Python · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/sepconv-slomo) · 个人维护

**用 PyTorch 实现基于自适应可分离卷积的视频插帧**

论文《Video Frame Interpolation via Adaptive Separable Convolution》的参考实现：给定两帧图像，以可分离方式使用自适应卷积生成中间帧，支持单帧对插帧与整段视频插帧两种运行方式，提供 l1 与 lf 两种模型分别用于定量评估与定性对比，附带基于 Middlebury 光流基准的 benchmark.py 验证脚本。许可仅限学术用途，商业使用需联系作者；仓库已被作者的新实现取代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 给定两帧生成中间帧，支持图像对与视频两种输入
- 提供 l1（定量评估）与 lf（定性对比）两种模型
- benchmark.py 基于 Middlebury 光流基准验证实现正确性
- 附 ICCV/CVPR 两篇论文的引用条目

## 适用场景

- 将低帧率视频插帧到更高帧率
- 对两帧图像生成中间过渡帧
- 复现论文中的定量评估流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L4: This is a reference implementation of Video Frame Interpolation via Adaptive Separable Convolution [1] using PyTorch
> L15: To run it on your own pair of frames, use the following command. You can either select the `l1` or the `lf` model, 

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/sepconv-slomo 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-26", "2026-12-13", "2026-12-16"]
    y-axis "stars" 1016 --> 1022
    line [1021, 1020, 1019, 1017, 1017]
```

2026-11-17 1,021 → 2026-12-16 1,017（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `60593c190992` · [字段定义](../../DATASET.md)*
