# sniklaus/softmax-splatting

⭐ 515 · Python · 推送 2026-12-05 · [GitHub](https://github.com/sniklaus/softmax-splatting) · 个人维护

**视频帧插值所需的可微前向形变 PyTorch 算子实现**

CVPR 2020 论文《Softmax Splatting for Video Frame Interpolation》的参考实现，提供可微前向形变算子 softmax splatting：通过平移不变的重要性度量处理多个源像素映射到同一目标像素的情形。支持对图像帧对或视频运行插值命令，附 Middlebury 光流基准验证脚本、数值更稳定版本 softsplat_stable.py，示例脚本依赖 OpenCV 读取图像与光流。许可仅限学术用途，商用需另行联系作者。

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

- softmax splatting 算子的 PyTorch/CUDA 参考实现
- 支持对图像帧对与视频文件直接运行插值命令
- 提供数值更稳定的 softsplat_stable.py 变体
- 附 Middlebury 与 Xiph 基准复现脚本

## 适用场景

- 对两帧图像之间做视频帧插值
- 在自己的光流模型中引入可微前向形变算子
- 复现论文中的 splatting 方法对比与基准指标

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a reference implementation of the softmax splatting operator, which has been proposed in Softmax Splatting f
> L12: python run.py --model lf --one ./images/one.png --two ./images/two.png --out ./out.png

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/softmax-splatting 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 511 --> 516
    line [514, 513, 512, 513, 514, 515, 515]
```

2026-11-16 514 → 2026-12-12 515（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e8dd2f47109f` · [字段定义](../../DATASET.md)*
