# GroundhogKing/TraceRAG

⭐ 4 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/GroundhogKing/TraceRAG) · 个人维护 · 中文 README

**可追踪检索过程的 RAG 问答工作平台**

TraceRAG 是一款桌面端 RAG 工作平台，支持导入 PDF、DOCX、表格与图片等多模态文档，通过本地 OCR 提取扫描页文字。检索层结合语义向量与 BM25 关键词检索并用 RRF 融合排名，提供查询改写、多询问生成、BGE 重排序三项可开关的检索优化项。用户可可视化查看每个内容块的解析报告与检索过程。支持接入 OpenAI、DeepSeek、通义千问、Claude、Gemini、Ollama 等服务，本地检索示例无需 API Key，面向 Windows 平台，需 Python 3.13 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hybrid RAG：语义向量与 BM25 检索经 RRF 融合排名去重
- 查询改写、多询问生成、BGE 重排序三项可配置优化
- 检索过程可视化与内容块解析报告
- 支持 PDF/DOCX/PPTX/XLSX 及多格式图片，本地 OCR 提取

## 适用场景

- 导入本地文档后做检索问答
- 查看 RAG 检索每一步的中间结果以理解检索行为
- 配置不同服务商的模型接口进行问答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: **一款能追踪检索过程的 RAG 工作平台。** 支持导入文档、PDF、表格或图片，融合使用 Hybrid RAG 和 Advanced RAG 的部分思想，提供可配置的检索优化项。支持用户可视化追踪 RAG 检索过程。
> L48: 打开「模型设置」，选择服务商，核对模型 ID 和 API Base URL，按需填写 API Key，点击「启用模型问答」。支持 OpenAI、DeepSeek、通义千问、Claude、Gemini、Ollama 和自定义兼容接口

## 星数曲线

```mermaid
xychart-beta
    title "GroundhogKing/TraceRAG 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b4219d57b35b` · [字段定义](../../DATASET.md)*
