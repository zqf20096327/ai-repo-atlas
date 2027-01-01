# Kohulan/DECIMER-Image-Segmentation

⭐ 160 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Kohulan/DECIMER-Image-Segmentation) · [官网](https://decimer.ai) · 组织维护

**从科学文献中检测并切分化学结构图的深度学习工具**

面向化学/文献信息学场景的 Python 包：读取现代 PDF、扫描历史页面与位图图像，用 Mask R-CNN 为每页的化学结构图生成掩码，经后处理扩展掩码后切出结构图，输出三种形式的图像片段，并可返回边界框与页码。切出的片段可送入 DECIMER Image Transformer 转为 SMILES。通过 PyPI 安装，模型权重（约 270 MB）在首次使用时下载；CPU 可运行，推荐 CUDA GPU 加速大批量任务。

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

- Mask R-CNN 检测 + 掩码扩展后切分化学结构
- 支持 PDF、扫描页与位图图像输入，可返回边界框与页码
- 页流式读取与批处理降低长文档内存占用
- 提供命令行脚本与 Python API 两种使用方式

## 适用场景

- 批量提取期刊论文与专利页中的化学结构图
- 处理扫描的历史文献页面并切分结构
- 为 OCSR 流程准备结构切图以转成 SMILES

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L24: countless scientific publications. DECIMER Segmentation is the first open-source, deep learning-based tool designed
> L25: automatically recognize and extract chemical structure depictions from scientific documents. It reads modern PDFs,
> L119: DECIMER Segmentation works in two stages. In the **detection stage**, a Mask R-CNN model looks at the page and mak

## 星数曲线

```mermaid
xychart-beta
    title "Kohulan/DECIMER-Image-Segmentation 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2027-01-01"]
    y-axis "stars" 156 --> 161
    line [157, 158, 160, 160]
```

2026-12-02 157 → 2027-01-01 160（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `239fcdcddaef` · [字段定义](../../DATASET.md)*
