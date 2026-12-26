# datalab-to/chandra

⭐ 12,905 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/datalab-to/chandra) · [官网](https://www.datalab.to) · 组织维护

**OCR 模型：将图像/PDF 转为保留版面的 HTML/Markdown/JSON**

由 Datalab 开发的 OCR 模型，将图像和 PDF 转换为结构化 HTML/Markdown/JSON 并保留版面信息，支持 90+ 种语言，覆盖表格、表单（含复选框）、手写、数学公式与复杂版面，并可抽取图像和图表及生成标题。推理支持两种方式：本地 HuggingFace transformers 或远程 vLLM 服务器；提供 CLI、Python API 与自包含 Web 查看器。模型权重采用修改版 OpenRAIL-M 许可，竞争性商业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将图像/PDF 转为 Markdown/HTML/JSON，输出含边界框的版块元数据
- 支持 90+ 种语言及手写、表格、数学、表单复选框
- 两种推理模式：本地 HuggingFace 或 vLLM 服务器
- 内置零额外依赖的交互式 Web 查看器 chandra_app

## 适用场景

- 把扫描件和 PDF 批量转成 Markdown/HTML 存档
- 识别含表格、公式、手写内容的复杂文档
- 多语言文档（阿拉伯语/日语/印地语等）的版面还原提取

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L20: Chandra OCR 2 is a state of the art OCR model that converts images and PDFs into structured HTML/Markdown/JSON whil
> L29: - Two inference modes: local (HuggingFace) and remote (vLLM server)

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/chandra 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12769 --> 12917
    line [12781, 12783, 12782, 12785, 12786, 12790, 12793, 12797, 12801, 12814, 12820, 12828, 12833, 12834, 12840, 12844, 12845, 12852, 12880, 12887, 12894, 12895, 12896, 12899, 12902, 12904, 12905]
```

2026-11-27 12,781 → 2026-12-26 12,905（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0ab1fe8a6cd2` · [字段定义](../../DATASET.md)*
