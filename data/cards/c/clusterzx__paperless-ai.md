# clusterzx/paperless-ai

⭐ 6,213 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/clusterzx/paperless-ai) · [官网](https://clusterzx.github.io/paperless-ai/) · 个人维护

**为 Paperless-ngx 文档库自动生成标题标签并支持归档问答**

Paperless-AI 分析文档并自动填写标题、标签、往来方、文档类型、日期和自定义字段，支持以自然语言向整个归档提问并给出带出处引用的回答。它可作为 Paperless-ngx（2.x/3.x）的扩展运行，也可用内置归档独立运行（上传、文件夹监听、邮件、WebDAV）。内建 PaddleOCR 本地识别扫描件（CPU/NVIDIA GPU），提供 MCP 服务器供 Claude 等 agent 检索和修改文档，含工作流、日历、备份、双因素认证与 SSO。通过 Docker 部署，提供初始化向导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动填写文档元数据（标题/标签/往来方/类型/日期/自定义字段）
- 自然语言归档问答，混合关键词与向量检索并引用出处
- PaddleOCR 本地 OCR（CPU 或 NVIDIA GPU），可生成可检索 PDF
- 内置 MCP 服务器供外部 AI agent 操作文档

## 适用场景

- 自动整理 Paperless-ngx 中新文档的元数据
- 用自然语言查询归档（如账单金额、合同签署日期）
- 无 Paperless-ngx 时用内置归档独立管理文档
- 通过 MCP 让 AI agent 检索和操作文档库

## 场景标签

`文档解析` `文档问答` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L8: **Paperless-AI** analyzes your documents and fills in title, tags, correspondent, document type, date and custom fie
> L10: AI providers: OpenAI, Anthropic (Claude), **Ollama (fully local)**, Azure OpenAI and every OpenAI-compatible API (D
> L19: - **Ask your archive** – questions in plain language, hybrid keyword and vector search, answers with sources

## 星数曲线

```mermaid
xychart-beta
    title "clusterzx/paperless-ai 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5955 --> 6236
    line [5978, 5992, 5991, 6008, 6015, 6021, 6023, 6031, 6033, 6099, 6133, 6137, 6142, 6146, 6151, 6160, 6167, 6168, 6172, 6176, 6182, 6189, 6195, 6205, 6209, 6211, 6213]
```

2026-11-07 5,978 → 2026-12-07 6,213（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `89533f7233c7` · [字段定义](../../DATASET.md)*
