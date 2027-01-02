# Bodhi42/Occular-ocr

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Bodhi42/Occular-ocr) · 个人维护

**对俄文文档图像与 PDF 做 OCR 识别的 Python 库**

面向俄文/英文文档的 OCR 库，输入图像或 PDF，输出纯文本、带坐标与置信度的行级结果、Markdown 表格和阅读顺序文本；也提供 ocr 命令行工具做单文件或整目录批量转换。管线由 DBNet 行检测、SVTR 识别模型与语言模型 beam 解码组成，支持 0/90/180/270° 页面旋转校正、去偏斜、神经去弯曲和实验性手写识别。模型文件首次使用时从 Hugging Face 下载；GPU 为可选项，无 CUDA 时自动落到 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DBNet 检测 + SVTR 识别 + 语言模型 beam 解码的 OCR 管线
- 支持图像与 PDF、整目录批量转换、表格输出与阅读顺序
- 可选 GPU：onnxruntime-gpu，无 CUDA 时自动回退 CPU
- 多语种西里尔文字模型与实验性手写识别

## 适用场景

- 批量识别俄文收据、表单、发票等扫描件
- 对多栏扫描页按阅读顺序提取文本
- 将整个扫描目录转换为 txt 文件

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Russian document OCR for images and PDFs**
> L16: It combines DBNet line detection with SVTR recognition and a language model. Install with
> L17: `pip install occular-ocr` and call `ocr("document.jpg")`. A GPU is optional.

## 星数曲线

```mermaid
xychart-beta
    title "Bodhi42/Occular-ocr 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 68 --> 73
    line [69, 70, 72, 72]
```

2026-12-03 69 → 2027-01-02 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `15731b9b0b39` · [字段定义](../../DATASET.md)*
