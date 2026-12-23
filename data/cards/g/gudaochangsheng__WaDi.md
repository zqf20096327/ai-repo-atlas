# gudaochangsheng/WaDi

⭐ 117 · Python · 推送 2026-12-13 · [GitHub](https://github.com/gudaochangsheng/WaDi) · [官网](https://gudaochangsheng.github.io/WaDi-Page/) · 组织维护 · 中文 README

**面向视觉生成研究者的少步蒸馏框架 WaDi 与 LoRaD 适配器**

CVPR 2026 论文的官方 PyTorch 实现，并提出期刊扩展版。方法上分析蒸馏中权重方向变化大于范数变化且呈低秩结构，据此提出 LoRaD（低秩旋转矩阵适配器），与 VSD 结合构建 WaDi 蒸馏框架；图像侧仅训练约 10% 的 U-Net/DiT 参数，期刊版扩展到少步视频、因果非对称蒸馏（块因果注意力 + KV cache）与音视频联合蒸馏，覆盖 SD1.5/SD2.1/PixArt/Wan2.1/MiniMax-H3。提供在线 Demo、图像推理代码与各版本权重；视频训练代码标注为待发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRaD：基于可学习低秩旋转矩阵的参数高效适配器
- 发布 SD1.5/SD2.1/PixArt/Wan2.1/MiniMax-H3 权重与推理代码
- 图像侧仅训练约 10% 的 U-Net/DiT 参数
- 支持可控生成、relation inversion 与高分辨率合成

## 适用场景

- 复现论文的少步蒸馏图像/视频生成实验
- 在自己的扩散模型上做参数高效的蒸馏适配
- 在浏览器中直接试用一步图像与四步音视频生成

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L190: **WaDi** is a weight direction-aware distillation framework for visual generation. Our analysis reveals that chang
> L192: The conference version (CVPR 2026) covers one-step image synthesis. This journal version extends WaDi to **few-ste
> L206: - ✅ Release image training and inference code

## 星数曲线

```mermaid
xychart-beta
    title "gudaochangsheng/WaDi 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 116 --> 128
    line [127, 126, 124, 122, 126, 117, 118, 117, 117]
```

2026-11-24 127 → 2026-12-23 117（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b1a919ecdfa6` · [字段定义](../../DATASET.md)*
