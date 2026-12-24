# overcuriousity/pdf2epub

⭐ 401 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/overcuriousity/pdf2epub) · 个人维护

**PDF 转 Markdown/EPUB 工具：用 AI 布局检测保留文档结构**

命令行工具，将 PDF 转换为结构化 Markdown 与 EPUB，依赖 marker-pdf/Transformers 等模型库进行智能布局检测、OCR、表格与图片提取。支持单文件与目录批量转换、指定页范围、多语言；EPUB 生成时交互式询问元数据，可用 --skip-epub 跳过。可选 GPU 加速（NVIDIA CUDA/AMD ROCm/Apple MPS），提供 CPU-only Docker 镜像及 ghcr.io 发布镜像。已知限制：多栏排版、复杂公式与字体检测可能需手动调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 智能布局检测，区分书籍与学术论文
- 表格检测、图片提取与 OCR 能力
- GPU 加速支持 NVIDIA CUDA、AMD ROCm 与 Apple Silicon
- 提供 Dockerfile 与 ghcr.io 镜像，支持批量目录转换

## 适用场景

- 把学术论文 PDF 转成 Markdown 用于笔记或再加工
- 将书籍 PDF 转成 EPUB 供电子阅读器阅读
- 批量转换一个目录下的所有 PDF

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Convert PDF files to nicely structured Markdown and EPUB format with intelligent layout detection.
> L21: - marker-pdf==1.10.2

## 星数曲线

```mermaid
xychart-beta
    title "overcuriousity/pdf2epub 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 385 --> 402
    line [386, 387, 388, 391, 392, 393, 394, 395, 396, 399, 400, 401, 401]
```

2026-11-25 386 → 2026-12-24 401（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `77c70f085402` · [字段定义](../../DATASET.md)*
