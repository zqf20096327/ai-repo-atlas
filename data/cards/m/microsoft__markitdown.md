# microsoft/markitdown

⭐ 200,292 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/markitdown) · 组织维护

**将各类文件与 Office 文档转换为 Markdown 的 Python 工具**

MarkItDown 是微软出品的轻量 Python 工具，将 PDF、PowerPoint、Word、Excel、HTML、EPub、音频、图像等格式转换为 Markdown，面向 LLM 与文本分析管道消费，输出保留标题、列表、表格、链接等文档结构。核心转换本地离线完成；可选接入 Azure Document Intelligence / Content Understanding 云端提取，提供 llm_client 接口调用大模型生成图像描述与语音转录（依赖网络服务），并支持第三方插件扩展。需 Python 3.10–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 14.1 天,年发版 8,132 位贡献者
- 涨星:近 1 天 **+252**(自 20261016 起算)
- 安装:pypi 包 `markitdown-ocr` 月下载 94,749
- 平台:— · 协议:OPENAI-API / MCP

## 能力要点

- 支持 PDF/Office/HTML/EPub/音频/图像/ZIP/YouTube URL 等多种输入转 Markdown
- 按格式提供可选依赖组（[pdf]、[docx]、[pptx] 等按需安装）
- 支持第三方插件机制，含基于 LLM Vision 的 markitdown-ocr 插件
- 可选接入 Azure Document Intelligence 与 Content Understanding 云端转换

## 适用场景

- 把本地文档批量转为 Markdown 供 LLM 分析管道使用
- 为 RAG 知识库预处理 Office 与 PDF 文档
- 需要云端结构化字段抽取（发票、收据）时接入 Azure 服务

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L9: MarkItDown is a lightweight Python utility for converting various files to Markdown for use with LLMs and related te
> L26: NOTE: Image captioning and speech transcription rely on web-hosted services.
> L313: To use Large Language Models for image descriptions (currently only for pptx and image files), provide `llm_client

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/markitdown 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 193866 --> 200665
    line [194432, 194790, 194942, 195105, 195238, 195367, 195538, 195782, 196096, 196683, 197018, 197247, 197449, 197854, 198097, 198464, 198608, 198752, 198851, 198995, 199184, 199412, 199643, 199800, 199929, 200099, 200099]
```

2026-11-08 194,432 → 2026-12-08 200,099（+5,667）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8d636b606419` · [字段定义](../../DATASET.md)*
