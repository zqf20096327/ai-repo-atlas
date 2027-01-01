# The-Kind-Sage/VARUNASTRA

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/The-Kind-Sage/VARUNASTRA) · [官网](https://rohitchand.me/work/varunastra/) · 个人维护

**用 U-Net 从 Sentinel-1/2 卫星影像生成洪水水体制图**

基于 PyTorch U-Net（ResNet-34 编码器）的洪水水体语义分割项目，在 Sen1Floods11 手工标注数据上训练，提供四个检查点：仅雷达与雷达+光学两种输入，含 optical dropout 训练以应对云层遮挡。输出水体/非水体/无数据三类掩膜及可选概率带。面向需要洪水制图的遥感使用者，提供 Streamlit 网页演示、Colab notebook 与从 Google Earth Engine 导出自定义区域的脚本。模型将所有地表水（河流湖泊）均标记，非仅洪水；预测需本地 GPU（README 写明按 RTX 50 系配置 cu128）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sentinel-1 SAR 为主输入，可穿透云层全天候成像，Sentinel-2 光学为可选补充
- optical dropout 训练版本在合成云覆盖 75% 时仍高于仅雷达模型的 IoU
- 提供 s2cloudless 云与云阴影掩膜，减少光学通道的假水体（Koshi 场景假水减少约 90%）
- Streamlit 三标签页演示：基准芯片对比、自有场景预测、结果展示

## 适用场景

- 对指定经纬度范围导出 Sentinel-1/2 影像并生成洪水分布图
- 在基准芯片上对比各模型与人工标注的分割差异
- 云雨季场景下用仅雷达模型做全天候水体识别

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Flood mapping from satellite imagery with deep learning.** Varunastra: the weapon of Varuna, Vedic god of the wate
> L7: Semantic segmentation of flood water (water / not water) from **Sentinel-1 radar** (optionally plus
> L8: **Sentinel-2 optical**) with a U-Net in PyTorch, trained on **Sen1Floods11**. It is built to run on

## 星数曲线

```mermaid
xychart-beta
    title "The-Kind-Sage/VARUNASTRA 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ea4d56b82ad8` · [字段定义](../../DATASET.md)*
