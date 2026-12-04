# sniklaus/revisiting-sepconv

⭐ 93 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/revisiting-sepconv) · 个人维护

**视频帧插值的 PyTorch 参考实现，两帧生成中间帧**

论文 Revisiting Adaptive Convolutions for Video Frame Interpolation（WACV 2021）的参考实现，基于 PyTorch。给定两帧图像，使用可分离形式的自适应卷积插值生成中间帧；支持对单帧对运行，也支持对整段视频逐帧插值。提供 benchmark.py 脚本，可用 Middlebury 光流基准示例验证实现运行是否正常。README 中未给出安装步骤与硬件要求说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两帧输入生成中间帧的视频帧插值实现
- 支持对图像帧对和整段视频运行
- 提供基于 Middlebury 光流基准的验证脚本

## 适用场景

- 将低帧率视频插值提升为中间帧更平滑的视频
- 对两帧图像生成中间过渡帧
- 复现论文结果并验证实现正确性

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a reference implementation of Revisiting Adaptive Convolutions for Video Frame Interpolation [1] using PyTor
> L14: python run.py --model paper --one ./images/one.png --two ./images/two.png --out ./out.png

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/revisiting-sepconv 星数(近 2 点)"
    x-axis ["2026-11-16", "2026-12-04"]
    y-axis "stars" 92 --> 94
    line [93, 93]
```

2026-11-16 93 → 2026-12-04 93（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eb6fed5460e5` · [字段定义](../../DATASET.md)*
