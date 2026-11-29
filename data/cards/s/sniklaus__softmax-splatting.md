# sniklaus/softmax-splatting

⭐ 513 · Python · 推送 2026-11-28 · [GitHub](https://github.com/sniklaus/softmax-splatting) · 个人维护

**研究者：PyTorch 可微前向扭曲算子 softmax splatting 参考实现**

论文 Softmax Splatting for Video Frame Interpolation（CVPR 2020）中 softmax splatting 算子的参考实现，基于 PyTorch 构建，用于可微前向扭曲，通过平移不变重要性度量消解多源像素映射到同一目标像素的冲突。提供 run.py 对帧对与视频执行插值，附 Middlebury 光流基准脚本与复现论文图的扭曲对比脚本。许可证声明仅限学术用途，商用需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- softmax splatting 算子的 PyTorch 参考实现（CUDA/CuPy）
- 支持对帧对图像与视频直接运行插值（run.py）
- 提供 Middlebury 光流基准脚本验证实现正确性
- 提供复现论文第三图（多种 splatting 方式对比）的脚本

## 适用场景

- 视频帧插值研究中使用可微前向扭曲算子
- 复现论文中 Middlebury/Xiph 基准指标
- 在自己的光流模型中集成 softmax splatting 模块

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a reference implementation of the softmax splatting operator, which has been proposed in Softmax Splatting f
> L21: For a quick benchmark using examples from the Middlebury benchmark for optical flow, run `python benchmark_middlebu

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/softmax-splatting 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-27", "2026-11-29"]
    y-axis "stars" 511 --> 515
    line [514, 513, 512, 513, 513]
```

2026-11-16 514 → 2026-11-29 513（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `50b0a81d5f53` · [字段定义](../../DATASET.md)*
