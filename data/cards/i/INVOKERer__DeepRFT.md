# INVOKERer/DeepRFT

⭐ 274 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/INVOKERer/DeepRFT) · 组织维护 · 中文 README

**图像去模糊模型 DeepRFT 的 PyTorch 实现，面向研究者**

论文《Intriguing Findings of Frequency Selection for Image Deblurring》（AAAI 2023 Oral）与《Deep Residual Fourier Transformation for Single Image Deblurring》的官方代码。基于 PyTorch 实现 DeepRFT 网络，将傅里叶频率选择机制嵌入 ResBlock 用于单图像去模糊与散焦去模糊。提供预训练权重的测试脚本（test.py，支持去模糊与散焦两种模式及 small/plus 变体）、训练脚本（train.py），权重可通过 Google Drive 或百度网盘获取；README 附 GoPro 数据集实验结果、引用信息与相关工作链接。使用需自建 conda 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Fourier 频率选择的 DeepRFT 去模糊网络实现
- 提供 test.py 对自有图片运行预训练模型（去模糊/散焦）
- 提供 train.py 训练脚本
- 论文被 AAAI 2023 接收（Oral）

## 适用场景

- 在 GoPro 等数据集上复现图像去模糊实验
- 对自己的模糊图片运行预训练模型做去模糊测试
- 在频率选择去模糊方法基础上开展后续研究

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: # Intriguing Findings of Frequency Selection for Image Deblurring (AAAI 2023 Oral)
> L10: # Deep Residual Fourier Transformation for Single Image Deblurring
> L22: The model is built in PyTorch 1.8.0 and tested on Ubuntu 18.04 environment (Python3.8, CUDA11.1).

## 星数曲线

```mermaid
xychart-beta
    title "INVOKERer/DeepRFT 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 273 --> 275
    line [274, 274]
```

2026-11-20 274 → 2026-12-19 274（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a7b1cf1f4983` · [字段定义](../../DATASET.md)*
