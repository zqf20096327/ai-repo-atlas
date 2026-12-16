# datalab-to/surya

⭐ 21,683 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/datalab-to/surya) · [官网](https://www.datalab.to) · 组织维护

**面向开发者的多语言文档 OCR、版面与表格识别模型库**

Surya 是一个 689M 参数的文档 OCR 与版面 VLM，提供版面分析、阅读顺序、OCR 文本识别和表格识别（HTML 输出，支持 colspan/rowspan 合并单元格），覆盖 91 种语言。surya-ocr 包本身是轻量客户端/编排器，首次使用时自动拉起 vllm（NVIDIA GPU，经 Docker/Podman）、llama-server（CPU/Apple Silicon）或 MLX 推理服务，也可指向现有 OpenAI 兼容服务。提供 CLI 命令、Python API、交互式网页查看器，并内置 AI agent skill 文件。代码 Apache 2.0，模型权重采用修改版 Open Rail-M 许可（研究/个人/小型初创免费，更大规模商用需购买许可）。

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

- 单 VLM 同时完成版面分析、OCR 与表格识别
- 自动拉起 vllm 或 llama-server 推理后端，也可接外部 OpenAI 兼容服务
- 91 种语言的 OCR 与阅读顺序估计
- surya_gui 浏览器查看器与 --skill 内置 agent skill

## 适用场景

- 批量识别扫描 PDF 与图片中的文本
- 检测文档版面块并输出阅读顺序
- 将文档中的表格识别为 HTML
- 为文档解析流水线提供 OCR 命令行工具

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: Surya is a 689M param document OCR and layout VLM with these features:
> L26: - Zero heavy local ML dependencies - `surya-ocr` is a lightweight client/orchestrator that talks to `vllm` (Docker 
> L69: pip install surya-ocr

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/surya 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 21592 --> 21691
    line [21600, 21606, 21608, 21611, 21616, 21621, 21629, 21628, 21634, 21632, 21636, 21640, 21646, 21654, 21659, 21666, 21671, 21674, 21678, 21681, 21683]
```

2026-11-18 21,600 → 2026-12-16 21,683（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `55c4091b6ea3` · [字段定义](../../DATASET.md)*
