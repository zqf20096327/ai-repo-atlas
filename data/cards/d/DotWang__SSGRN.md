# DotWang/SSGRN

⭐ 18 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DotWang/SSGRN) · 个人维护

**面向高光谱图像分类的图卷积论文官方实现**

TNNLS 2023 论文 SSGRN 的官方 PyTorch 实现，基于图卷积对高光谱图像做分类。README 给出完整使用流程：安装 PyTorch 1.9 与 Python 3.8、克隆仓库、编译 SSN 扩展（需 GCC），随后通过 trainval.py 一个脚本完成训练、验证、测试与预测，并保存评估精度、训练模型与分类图；Houston 数据集需使用 part 模式并配置输入尺寸与重叠参数。附论文引用条目及同组四个相关工作链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 实现的图卷积高光谱分类模型
- 单一 trainval.py 脚本完成训练/验证/测试/预测
- 包含需编译安装的 SSN 扩展模块
- 输出分类图与评估精度

## 适用场景

- 复现论文中的高光谱图像分类结果
- 在 Salinas、Houston 等数据集上训练图卷积分类模型
- 作为高光谱分类研究的代码基础

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: ### Pytorch implementation of our paper for graph convolution based hyperspectral image classification.
> L23: 4. Training, validation, testing and prediction with ***trainval.py*** :

## 星数曲线

```mermaid
xychart-beta
    title "DotWang/SSGRN 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-23 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7080bbf71cc0` · [字段定义](../../DATASET.md)*
