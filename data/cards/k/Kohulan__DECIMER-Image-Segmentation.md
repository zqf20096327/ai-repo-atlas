# Kohulan/DECIMER-Image-Segmentation

⭐ 160 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Kohulan/DECIMER-Image-Segmentation) · [官网](https://decimer.ai) · 组织维护

**从期刊论文页面自动检测并切分化学结构图**

开源深度学习工具，读取现代 PDF、扫描历史页面与位图图像，用 Mask R-CNN 检测每页的化学结构并生成掩码，经掩码扩展后切出结构图像，输出原切图、黑白图与 299×299 归一化图三种版本。切出结果可送入 DECIMER Image Transformer 转为 SMILES 字符串。模型权重约 270 MB，首次使用时自动下载。通过 pip 或 GitHub 源码安装，支持 PDF 逐页流式读取、批量推理与命令行脚本。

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

- Mask R-CNN 检测加掩码扩展的两阶段切分流程
- 读取 PDF、扫描页与图像文件，支持返回边界框与页码
- 模型权重首次使用自动下载并本地缓存
- 支持批量推理、页流式读取与检测参数配置

## 适用场景

- 批量提取论文或专利 PDF 中的化学结构图
- 为 OCSR 流程准备结构切分输入
- 处理扫描的历史文献页面中的结构图像

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L24: countless scientific publications. DECIMER Segmentation is the first open-source, deep learning-based tool designed
> L119: DECIMER Segmentation works in two stages. In the **detection stage**, a Mask R-CNN model looks at the page and mak

## 星数曲线

```mermaid
xychart-beta
    title "Kohulan/DECIMER-Image-Segmentation 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-12", "2026-12-22"]
    y-axis "stars" 156 --> 161
    line [157, 158, 160, 160]
```

2026-11-23 157 → 2026-12-22 160（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3ee7974d2796` · [字段定义](../../DATASET.md)*
