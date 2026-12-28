# Thomasbehan/LesNet

⭐ 18 · Python · MPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Thomasbehan/LesNet) · 个人维护

**面向皮肤病灶分诊的深度学习检测工具**

基于深度学习的皮肤癌检测开源项目，包含数据预处理、模型构建与性能评估代码。核心机制：EfficientNetV2-S/DINOv2 骨干融合图像与患者元数据，输出三档分诊（良性/可疑/恶性）加辅助细粒度诊断头，带温度校准、OOD/质量门控与 conformal prediction，不确定时弃权。基于 Pyramid 框架的 Web 应用可拍照评分并追踪病灶，另提供离线 Android APK。数据来自 ISIC Archive（531,667 张标注图像）。声明仅供研究/分诊，非诊断用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三档分诊系统（良性/可疑/恶性），灵敏度优先且不确定时弃权
- 融合图像特征与患者元数据（年龄/性别/部位），带 OOD 门控与温度校准
- JEPA 子系统提供 Small/Medium/Large 变体，Small 在 512 MB 内存预算内运行
- Web 应用支持 6 种语言，Android 版可在无网络环境下本地评分

## 适用场景

- 拍照后获得何时就医的分诊建议
- 在无网络环境下用 Android 应用对病灶照片评分
- 基于 ISIC 数据开展皮肤病灶分析研究

## 场景标签

`目标检测` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: > LesNet is an open-source project for deep learning-based skin cancer detection. It aims to create a reliable tool 
> L115: An EfficientNetV2-S backbone fuses image features with patient metadata (age/sex/site) into a
> L145: Scan a spot with a phone or computer, get advice on how soon to have it seen, look at it in 3D, and track it over 

## 星数曲线

```mermaid
xychart-beta
    title "Thomasbehan/LesNet 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5fa67d73a643` · [字段定义](../../DATASET.md)*
