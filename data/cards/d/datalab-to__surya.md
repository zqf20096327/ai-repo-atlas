# datalab-to/surya

⭐ 21,690 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datalab-to/surya) · [官网](https://www.datalab.to) · 组织维护

**面向开发者的 90+ 语言 OCR、版面分析与表格识别工具**

Surya 是一个 689M 参数的文档 OCR 与版面视觉语言模型，随附轻量 Python 客户端。功能覆盖 OCR 文本识别、版面检测与阅读顺序、表格识别（输出含 colspan/rowspan 的 HTML）以及公式识别（KaTeX 兼容 LaTeX）。客户端本身不含重型 ML 依赖，首次运行时自动拉起 vLLM（Docker/Podman）、llama-server（llama.cpp）或 MLX 推理后端；权重约 1.4 GB，从 Hugging Face 下载。提供 CLI、Python API 与浏览器交互查看器，输出统一 results.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 689M 参数 VLM 单模型完成 OCR、版面、表格识别
- 轻客户端架构：vLLM / llama.cpp / MLX 三种推理后端
- CLI 与 Python API，输出结构化 results.json（含置信度与多边形坐标）
- --keep_server 复用常驻推理服务器；--skill 提供 AI agent 技能文件

## 适用场景

- 把扫描 PDF 或图片批量转成带版面标签的文本
- 识别文档中的表格并导出 HTML
- 处理 90+ 语言（含日文表单、手写信件）的文档 OCR
- 为 AI agent 管道提供 --stdout JSON 文档解析输出

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L20: Surya is a 689M-parameter vision-language model for document OCR and layout, with a lightweight
> L28: - **No heavy local ML dependencies** - `surya-ocr` is a lightweight client that talks to `vllm` (Docker / Podman), 
> L55: pip install surya-ocr

## 星数曲线

```mermaid
xychart-beta
    title "datalab-to/surya 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 21600 --> 21700
    line [21608, 21611, 21616, 21621, 21629, 21628, 21634, 21632, 21636, 21640, 21646, 21654, 21659, 21666, 21671, 21674, 21678, 21681, 21683, 21684, 21687, 21692, 21691, 21690]
```

2026-11-22 21,608 → 2026-12-21 21,690（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `dcc088ef66b8` · [字段定义](../../DATASET.md)*
