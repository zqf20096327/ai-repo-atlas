# Juanpacol/Ether

⭐ 46 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/Juanpacol/Ether) · [官网](https://ether-self-five.vercel.app) · 个人维护

**给放射科医生的脑瘤 MRI AI 辅助第二意见原型**

结合经典影像组学与深度学习（EfficientNet-B0 嵌入）的脑 MRI 分类支持系统原型，面向资源受限环境的放射科医生。包含 FastAPI 后端、独立 ML 引擎、Next.js 前端三部分，提供上传检查、分类、带引用的临床报告与流式聊天。当前仅支持 JPG/PNG 输入，DICOM 与 Grad-CAM 尚未实现；已发布模型 macro-F1 0.807，未达 0.90 目标，未在临床数据上验证，不可用于临床决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合管线：45 维影像组学特征 + 冻结 EfficientNet-B0 嵌入
- 训练管线含分组交叉验证、校准与捷径审计
- 带引用的临床报告与流式聊天（含消费上限）
- 模型以 GitHub Release 发布并记录权重来源

## 适用场景

- 对脑 MRI 扫描获得 AI 辅助的第二意见参考
- 研究混合影像组学+CNN 管线的工程实现
- 了解 CDSS 原型的后端/ML 引擎/前端架构

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: A Clinical Decision Support System (CDSS) prototype that combines classical radiomics and deep learning to give an A
> L13: |**ML engine**|JPG/PNG loader, quality gate with calibrated thresholds, brain mask, 45 radiomic features, frozen Ef
> L25: - **ML engine** (`app/ml_engine`): a standalone package with the hybrid pipeline (radiomics + CNN).

## 星数曲线

```mermaid
xychart-beta
    title "Juanpacol/Ether 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-14 46 → 2026-12-18 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c58780c26653` · [字段定义](../../DATASET.md)*
