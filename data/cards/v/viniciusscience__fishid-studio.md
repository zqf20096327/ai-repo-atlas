# viniciusscience/fishid-studio

⭐ 41 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/viniciusscience/fishid-studio) · [官网](https://fishid.tech) · 个人维护

**面向渔业与科研的海洋鱼类识别、跟踪与体长测量平台**

源自 UNIVALI 应用计算硕士研究的开源计算机视觉平台，通过照片、手机摄像头和视频自动识别 10 种大型洄游海洋鱼类（Top-3 概率排序、学名与分类信息）。核心机制：Keras ConvNeXt-Tiny 分类、YOLO-World + SAM 2.1 自动分割、ByteTrack 多目标跟踪、Grad-CAM 可解释性；电子监测（EM）模块对渔船甲板视频做个体计数、px↔cm 校准的体长测量与误差估计。通过 Docker Compose 部署，前端为 Streamlit + PixiJS WebGL，后端 FastAPI，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 种中上层鱼类识别，训练集 6,200+ 图像
- 电子监测管线：计数、体长测量（±% 误差）、px↔cm 交互校准
- YOLO-World + SAM 2.1 自动分割与 ByteTrack 视频跟踪
- 提供训练、分割、跟踪、基准实验的可复现脚本套件

## 适用场景

- 渔船电子监测（EM）视频的物种识别与卸货审计
- 海洋科研中的鱼类体长生物测量
- 手机拍照快速识别中上层鱼类物种
- 用自有物种数据在 Colab 上训练定制模型

## 场景标签

`科研工具` `目标检测` `图像视频处理` · 领域:学习与行业

## 证据(README 行号)

> L33: **FishID Studio** é uma plataforma aberta de visão computacional voltada à **identificação automatizada de grandes 
> L37: Identificação inteligente de **10 grandes espécies pelágicas migratórias** (atuns, agulhões, espadarte e dourado-do
> L92: - **📊 Monitoramento Eletrônico (EM) — Contagem & Biometria:** aba dedicada no FishID Studio para auditar vídeos lon

## 星数曲线

```mermaid
xychart-beta
    title "viniciusscience/fishid-studio 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03"]
    y-axis "stars" 18 --> 43
    line [20, 26, 33, 34, 38, 41, 41]
```

2026-11-25 20 → 2026-12-03 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `04e37c901164` · [字段定义](../../DATASET.md)*
