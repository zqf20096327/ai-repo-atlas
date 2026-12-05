# sniklaus/softmax-splatting

⭐ 514 · Python · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/softmax-splatting) · 个人维护

**给视觉研究者提供可微前向形变算子的 PyTorch 参考实现**

softmax splatting 算子的参考实现，出自 CVPR 2020 论文《Softmax Splatting for Video Frame Interpolation》，基于 PyTorch 并依赖 CUDA/CuPy。用途是对两帧图像或视频执行帧插值：run.py 支持以图像对或视频为输入生成输出；benchmark_middlebury.py 用 Middlebury 光流基准验证实现是否符合预期；另提供脚本复现论文第三图，对比 summation/average/linear/softmax splatting。许可证限定仅限学术用途，商用需联系作者。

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

- softmax splatting 算子的参考实现，支持可微前向形变
- run.py 支持图像对与视频两种输入的帧插值
- 提供 Middlebury 光流基准脚本验证实现正确性
- 可复现论文中多种 splatting 方式的对比

## 适用场景

- 给视频帧插值模型提供可微的 forward warping 模块
- 用 Middlebury/Xiph 基准复现论文指标
- 比较不同 splatting 策略对插值结果的影响

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a reference implementation of the softmax splatting operator, which has been proposed in Softmax Splatting f
> L12: python run.py --model lf --one ./images/one.png --two ./images/two.png --out ./out.png

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/softmax-splatting 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-27", "2026-12-03", "2026-12-05"]
    y-axis "stars" 511 --> 515
    line [514, 513, 512, 513, 514, 514]
```

2026-11-16 514 → 2026-12-05 514（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `9d76704ebc94` · [字段定义](../../DATASET.md)*
