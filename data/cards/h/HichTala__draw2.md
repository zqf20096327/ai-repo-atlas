# HichTala/draw2

⭐ 85 · Python · AGPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/HichTala/draw2) · [官网](https://hichtala.github.io/draw2/) · 个人维护

**在各类图像（尤其对决画面）中检测识别游戏王卡牌的模型工具**

DRAW 2 是针对 Yu-Gi-Oh! 卡牌的目标检测器，支持从图片、视频或网络摄像头输入中定位并识别卡牌，可结合牌组 ydk 文件提升识别效果，输出支持多语言卡名显示。通过 pip 从源码安装，以 python -m draw 命令行运行。另提供第三方 OBS 插件，可将检测结果实时叠加到直播或录屏画面中，使用者无需编程技能即可使用插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持图片、视频、网络摄像头三种输入源的卡牌检测
- OBS 插件实时显示检测到的卡牌
- 支持 ydk 牌组文件辅助识别，卡名支持 EN/FR/IT/DE/PT 五种语言

## 适用场景

- 在直播或录像中实时叠加显示对决中打出的卡牌
- 从线下对决的照片或视频中识别卡牌
- 结合自己的牌组文件提升卡牌识别效果

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L18: DRAW 2 (which stands for **D**etect and **R**ecognize **A** **W**ide range of cards version 2) is an object detecto
> L22: It now includes a plugin for OBS that lets users seamlessly integrate the
> L66: ```shell

## 星数曲线

```mermaid
xychart-beta
    title "HichTala/draw2 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-26", "2026-11-29"]
    y-axis "stars" 80 --> 86
    line [81, 82, 81, 83, 84, 85, 85]
```

2026-10-27 81 → 2026-11-29 85（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3755d1cf9b35` · [字段定义](../../DATASET.md)*
