# datalab-to/chandra

⭐ 12,814 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/datalab-to/chandra) · [官网](https://www.datalab.to) · 组织维护

**OCR 模型：将图像与 PDF 转为保留版面的 HTML/Markdown/JSON**

由 Datalab 开发的开源 OCR 模型，将图像和 PDF 转换为结构化的 HTML、Markdown 或 JSON 输出，同时保留版面信息，覆盖表格、表单（含复选框）、手写、数学公式与图表的识别，支持 90+ 语言。提供 CLI 与 Python SDK 两种使用方式，推理支持本地 HuggingFace 与远程 vLLM 服务器两种模式，输出包含边界框与标签的版块 chunks 及提取的图片。代码为 Apache 2.0，模型权重采用修改版 OpenRAIL-M 许可（研究/个人/小型创业公司免费，商业自托管需另行授权）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像/PDF 转 Markdown/HTML/JSON，保留版面与边界框信息
- 支持 90+ 语言、手写、数学公式、表单与复杂表格
- 两种推理模式：本地 HuggingFace 与远程 vLLM 服务器
- 自带交互式 Web 查看器与 AI agent skill

## 适用场景

- 把扫描版 PDF 批量转成结构化 Markdown
- 识别含表格、公式的学术论文并保留版面
- 处理多语言手写文档的数字化
- 为文档解析流程提供本地或 vLLM 部署的 OCR 后端

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: Chandra OCR 2 is a state of the art OCR model that converts images and PDFs into structured HTML/Markdown/JSON whil
> L47: - Two inference modes: local (HuggingFace) and remote (vLLM server)

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/chandra 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12539 --> 12839
    line [12564, 12696, 12699, 12700, 12711, 12718, 12724, 12726, 12729, 12732, 12736, 12738, 12743, 12744, 12775, 12781, 12783, 12782, 12785, 12786, 12790, 12793, 12797, 12801, 12814]
```

2026-11-07 12,564 → 2026-12-07 12,814（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b619ed998396` · [字段定义](../../DATASET.md)*
