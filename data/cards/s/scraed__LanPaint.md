# scraed/LanPaint

⭐ 1,522 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/scraed/LanPaint) · 个人维护

**ComfyUI 无训练 inpainting 采样器节点：按掩码局部重绘图像/视频**

以 ComfyUI 自定义节点形式提供的 training-free inpainting 采样器，通过多轮 Langevin 迭代（"think mode"）在去噪前做部分条件采样，配合预训练扩散/整流模型实现掩码约束的局部编辑，无需微调或反向传播。升级版 LanPaint+（论文中称 SoftPaint）支持 0-1 连续软掩码作为编辑强度，覆盖图像与视频，并可将逐帧掩码与音频区间编码为嵌套 latent 做音视频联合重绘。使用方式与默认 KSampler 相同。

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

- training-free：直接兼容现有扩散/整流模型，无需微调
- 软掩码（LanPaint+）：掩码值 0-1 连续控制重绘强度
- 视频逐帧掩码编辑器，掩码可写入 mp4 元数据随文件分发
- 支持视频+音频一次性 inpainting（MiniMax H3 AV pipeline）

## 适用场景

- 图像局部重绘/扩图/物体替换
- 人物一致的局部生成
- Wan 2.2 等模型下 40 帧以内视频局部编辑
- Z-Image 参考图的局部软强度重绘

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L17: - Training-free image inpainting
> L133: - **Universal Compatibility** – Works instantly with almost any model (**Ideogram4, Krea2, Z-image, Z-image-base, 
> L149: 1. **Install ComfyUI**: Follow the official ComfyUI installation guide to set up ComfyUI on your system. Or ensure

## 星数曲线

```mermaid
xychart-beta
    title "scraed/LanPaint 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1499 --> 1524
    line [1501, 1502, 1509, 1510, 1511, 1512, 1513, 1514, 1517, 1518, 1519, 1522, 1522]
```

2026-12-02 1,501 → 2027-01-01 1,522（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1fd8d8b55dc6` · [字段定义](../../DATASET.md)*
