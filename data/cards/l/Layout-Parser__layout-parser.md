# Layout-Parser/layout-parser

⭐ 5,782 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Layout-Parser/layout-parser) · [官网](https://layout-parser.github.io/) · 组织维护

**文档图像分析的深度学习工具包：布局检测与 OCR**

面向文档图像分析（DIA）任务的 Python 工具包，提供深度学习布局检测模型的统一 API（如 lp.AutoLayoutModel，4 行代码完成检测）、针对文档场景设计的布局数据结构与过滤 API、对检测区域执行 OCR 的 agent 接口（内置 TesseractAgent）、布局可视化，以及 json/csv/PDF 格式的布局数据加载。同时作为开放平台供社区共享布局检测模型与 DIA 流水线。按需通过 pip extras 分组安装基础库、布局模型或 OCR 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 调用多种深度学习布局检测模型（4 行代码完成检测）
- 针对文档分析设计的布局数据结构与区域过滤 API
- 内置 TesseractAgent 对检测区域执行 OCR
- 支持加载 json/csv/PDF 格式的布局数据

## 适用场景

- 对扫描文档做版面检测并提取文本区域
- 将文档 OCR 输出转换为结构化数据
- 分析复杂文档的层级版面结构

## 场景标签

`目标检测` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L13: - LayoutParser provides a rich repository of deep learning models for layout detection as well as a set of unified 
> L21:   layout = model.detect(image)
> L37:   ocr_agent = lp.TesseractAgent()

## 星数曲线

```mermaid
xychart-beta
    title "Layout-Parser/layout-parser 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5777 --> 5783
    line [5778, 5780, 5781, 5782, 5782]
```

2026-12-23 5,778 → 2027-01-02 5,782（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0547a477725e` · [字段定义](../../DATASET.md)*
