# sniklaus/pytorch-liteflownet

⭐ 432 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/pytorch-liteflownet) · 个人维护

**给开发者用的 LiteFlowNet 光流估计 PyTorch 复现**

LiteFlowNet 光流估计网络的个人 PyTorch 复现，目标与官方 Caffe 版本结果一致。提供 run.py 脚本，对输入的一对图像运行推理并输出 .flo 光流文件，可选三种模型。作者声明无法保证复现完全正确，但在其测试样例中结果与原实现基本一致，数值偏差源于 Caffe 与 PyTorch 插值函数的差异。原论文材料仅限研究用途，需遵守原作者许可条款并按要求引用。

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

- LiteFlowNet 的 PyTorch 复现，输出 .flo 光流文件
- 提供三种可选模型
- 与官方 Caffe 版本结果一致（作者测试样例内）

## 适用场景

- 对一对图像估计光流
- 需要 PyTorch 环境下运行 LiteFlowNet 推理
- 复现论文中的光流估计结果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L2: This is a personal reimplementation of LiteFlowNet [1] using PyTorch. Should you be making use of this work, please 
> L14: python run.py --model default --one ./images/one.png --two ./images/two.png --out ./out.flo

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/pytorch-liteflownet 星数(近 3 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-12-04"]
    y-axis "stars" 431 --> 435
    line [434, 432, 432]
```

2026-11-16 434 → 2026-12-04 432（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `70847f65ba4b` · [字段定义](../../DATASET.md)*
