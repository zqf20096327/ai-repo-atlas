# eulercodes/edepth

⭐ 42 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/eulercodes/edepth) · 个人维护

**基于 DINOv2+DPT 的单目深度估计 PyTorch 训练与推理库**

提供从单张 RGB 图像估计深度的完整训练与推理管线：DINOv2 ViT 编码器提取特征，DPT 解码器（四级特征金字塔）生成全分辨率深度图。同一代码库支持 relative（仿射不变视差，scale-shift-invariant 损失+梯度匹配）与 metric（米制深度，SiLog 损失）两种模式，支持任意输入分辨率、命令行覆盖配置、torchrun 多 GPU 训练与 ONNX 导出。当前版本 2.0 为重写版本，未发布预训练权重与基准数字。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 同一代码库支持 relative（仿射不变视差）与 metric（米制深度）两种模型
- DINOv2 编码器 + 四级特征金字塔 DPT 解码器，任意输入分辨率输出对齐输入
- 90+ 自动化测试（CPU 离线合成数据）覆盖管线
- 支持 ONNX 导出与 torchrun 多 GPU 训练

## 适用场景

- 训练自己的单目深度估计模型（NYU/KITTI 等布局数据集）
- 将训练好的深度模型导出为 ONNX 部署
- 作为 DINOv2+DPT 架构的研究/开发基线代码

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: **edepth** estimates depth from a single RGB image. A DINOv2 vision transformer
> L10: into a full-resolution depth map. One codebase trains two kinds of model:
> L70: - Works at **any input resolution** (multiples of 14 are snapped internally; the output always matches the input si

## 星数曲线

```mermaid
xychart-beta
    title "eulercodes/edepth 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-16 42 → 2026-12-17 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f05e1078b33b` · [字段定义](../../DATASET.md)*
