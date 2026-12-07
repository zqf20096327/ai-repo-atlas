# foorgange/unet-me

⭐ 10 · Python · 推送 2026-12-03 · [GitHub](https://github.com/foorgange/unet-me) · 个人维护 · 中文 README

**面向 Vaihingen 六类分割的 PyTorch U-Net 训练评估代码**

经典 U-Net 的 PyTorch 实现，含编码器、解码器与跳跃连接，附带 Vaihingen 遥感数据集加载、训练、验证与 mIoU 计算代码。`main.py` 提供 train 与 eval 两种模式，自动选择 CUDA 或 CPU 设备。限制：仓库无 requirements.txt、无 LICENSE 文件，eval 模式只加载权重、不生成分割图也不计算测试集指标，类别数固定为 6，训练集与验证集从同一目录加载且无自动划分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- U-Net 模型实现：四级下采样、四级上采样与对应跳跃连接
- Vaihingen 数据集加载：RGB 标签映射为 0-5 类别并缩放至 256×256
- 训练支持随机翻转与 90/180/270 度旋转的数据增强
- 按验证集 mIoU 保存最优模型，提供逐类 IoU 与平均 IoU 计算

## 适用场景

- 在 Vaihingen 遥感数据集上训练 U-Net 做六类语义分割
- 作为学习 U-Net 结构与训练流程的参考实现
- 复用其数据加载与标签颜色映射代码处理自有分割数据集

## 场景标签

`目标检测` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: unet-me 是一个经典 U-Net 的 PyTorch 实现，包含编码器、解码器和跳跃连接。仓库附带 Vaihingen 数据集加载、训练、验证和 mIoU 计算代码。
> L15: 当前实现面向 6 类遥感语义分割，输入图像为 RGB 三通道。`main.py` 提供 `train` 和 `eval` 两种模式；仓库没有独立的 `predict.py`，`eval` 模式目前只加载模型权重。
> L25: |评估指标|提供逐类 IoU 和平均 IoU 计算|

## 星数曲线

```mermaid
xychart-beta
    title "foorgange/unet-me 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-07 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f54fc009f6b9` · [字段定义](../../DATASET.md)*
