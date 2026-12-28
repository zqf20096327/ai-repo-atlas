# arpitpatel25/ReadAnyDoc

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/arpitpatel25/ReadAnyDoc) · [官网](https://readanydoc.com) · 个人维护

**面向 LLM 的开源文档解析与智能文档处理库**

以视觉模型逐页读取 PDF、扫描件、照片和 Office 文件，输出带词级引用的 Markdown、表格、类型化数据块与按 schema 提取的字段。默认使用 Claude Haiku（自有 API key），也可配置 OpenAI 模型或通过 Ollama、vLLM、OpenAI 兼容端点使用本地视觉模型。以 Python 库、CLI 和 MCP 服务器形式提供，并兼容 Reducto 的 HTTP API。基准表标注条形码与图表暂不支持，速度慢于部分对比对象。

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

- 解析与提取结果带词级引用与页面位置（bounding box）
- 兼容 Reducto HTTP API，现有集成改 URL 即可接入
- 支持 Claude、OpenAI 及 Ollama/vLLM 本地视觉模型
- 提供 Python 库、CLI、MCP 服务器多种形态

## 适用场景

- 把发票、银行流水、保险理赔单提取为带出处的 JSON/CSV
- 将扫描件与 PDF 转为带页码引用的 Markdown 供 RAG 使用
- 自建 Reducto 兼容解析服务器替换现有集成

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: **Reducto, but open source.** ReadAnyDoc is open-source document parsing for LLMs, a Reducto alternative:
> L35: ReadAnyDoc reads every page of a PDF, scan, photo or Office file with a vision model (Claude Haiku 5.5 by default;
> L39: form fields, headers and footers, table checks, word-level citations. It runs as a Python library or as a server

## 星数曲线

```mermaid
xychart-beta
    title "arpitpatel25/ReadAnyDoc 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-28"]
    y-axis "stars" 10 --> 29
    line [11, 12, 13, 26, 27, 28, 28]
```

2026-11-29 11 → 2026-12-28 28（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `95afd6e44236` · [字段定义](../../DATASET.md)*
