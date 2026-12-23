# KingsleyOWO/Semark

⭐ 26 · Python · Apache-2.0 · 推送 2026-10-27 · [GitHub](https://github.com/KingsleyOWO/Semark) · 个人维护 · 中文 README

**自托管文档处理服务：把 PDF/Office/图片转成可校验的 RAG Markdown**

Semark 是自托管文档处理服务：MinerU 与原生 Word 解析提取文本、表格与图片，视觉模型处理表单、流程图、图表与软件截图，支持本地 Ollama 或任意 OpenAI 兼容 API。核心机制是逐页校验：模型比对源页面与输出，修复后复查，未验证内容明确标注而非猜测；交付前检查源文本覆盖率并生成质量报告。输出主文档加图片/表格/表单子文档、chunks.jsonl 与 source map。单文档默认处理上限 6 小时；API 无鉴权，仅限本机或可信网络使用。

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

- 逐页校验机制：比对源页面与输出，未读区域标记为不可读而非猜测
- 截图/表单/流程图转为可检索文本，合并列表格从图像重建网格
- 输出 chunks.jsonl 与 source map，可直接导入知识库
- 可全本地或局域网运行，文档不离开本机（除非配置远程端点）

## 适用场景

- 把含大量截图和表单的文档导入 RAG 知识库
- 要求源文本无丢失、可溯源的文档数字化
- 本机/局域网内处理涉密或敏感文档

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: > Turn PDFs, Word files, slides and images into RAG-ready Markdown, checked page by page against the source, with ev
> L7: Semark is a self-hosted document processing service. It extracts text, tables and pictures with MinerU and native Wo
> L53: 4. **Verify page by page**: every page is listed, and a model compares the source page with what was delivered. Whe

## 星数曲线

```mermaid
xychart-beta
    title "KingsleyOWO/Semark 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-24 26 → 2026-12-23 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `35fc07d5ffbd` · [字段定义](../../DATASET.md)*
