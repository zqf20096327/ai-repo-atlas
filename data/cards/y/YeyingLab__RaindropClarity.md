# YeyingLab/RaindropClarity

⭐ 80 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/YeyingLab/RaindropClarity) · [官网](https://arxiv.org/abs/2407.16957) · 组织维护

**面向研究者的昼夜雨滴去除数据集与扩散模型基线**

ECCV 2024 发布的雨滴去除数据集，含 15,186 对白天（5,442）与夜间（9,744）雨滴-清晰背景图像，覆盖雨滴聚焦与背景聚焦两类。仓库提供训练/验证/测试数据下载（Dropbox/BaiduPan/GoogleDrive）、预训练 DiT 扩散模型 checkpoint、PSNR/SSIM 评估脚本及 8 个模型的测试与训练命令。代码与模型 MIT 许可，限学术及非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15,186 对图像，区分白天/夜间及雨滴/背景聚焦
- 提供预训练扩散模型 checkpoint（patch_size=2/4）
- 提供 8 种雨滴去除模型的评测脚本
- 配套 CVPR-NTIRE 2025 挑战赛数据

## 适用场景

- 训练与评测雨滴去除图像复原模型
- 研究夜间或雨滴聚焦场景的低层视觉复原
- 参与 NTIRE 雨滴去除挑战赛

## 场景标签

`图像视频处理` `模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: > Raindrop Clarity: A Dual-Focused Dataset for Day and Night Raindrop Removal
> L37:  Existing raindrop removal datasets have two shortcomings. First, they consist of images captured by cameras with a
> L104: The code and models in this repository are licensed under the MIT License for academic and other non-commercial us

## 星数曲线

```mermaid
xychart-beta
    title "YeyingLab/RaindropClarity 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 79 --> 81
    line [80, 80]
```

2026-12-23 80 → 2026-12-24 80（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6f086e17c84c` · [字段定义](../../DATASET.md)*
