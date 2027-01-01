# clusterzx/paperless-ai

⭐ 6,356 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/clusterzx/paperless-ai) · [官网](https://clusterzx.github.io/paperless-ai/) · 个人维护

**为 Paperless-ngx 或独立档案库自动补全文档元数据并支持全库问答**

Paperless-AI 分析文档，自动填写标题、标签、往来方、文档类型、日期与自定义字段，并支持以自然语言对整个档案提问、答案附带来源引用。可扩展 Paperless-ngx（2.x/3.x），也可脱离其独立运行内置档案库（支持上传、文件夹监视、邮件、WebDAV 等入口）。OCR 用本地 PaddleOCR（CPU 或 NVIDIA GPU），AI 提供方包括 OpenAI、Claude、Ollama、Azure 及 OpenAI 兼容 API；另提供 MCP server 供 Claude 等 agent 调用。部署以 docker compose 为主，README 提示勿将实例直接暴露到公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动处理新文档的标题、标签、类型、日期与自定义字段元数据
- 混合关键词与向量检索的全库问答，答案带来源引用
- 本地 PaddleOCR（CPU/NVIDIA GPU）读取扫描件，可生成可搜索 PDF
- 内置 MCP server，供 Claude、Hermes、OpenCode 等 agent 检索与操作文档

## 适用场景

- 自动为扫描文档补全标题、标签与元数据，减少手工整理
- 用自然语言查询如'最近一次电费金额是多少'并查看出处
- 在完全本地（Ollama）环境下处理含敏感信息的档案
- 将损坏的扫描件通过本地 OCR 修复为可搜索 PDF

## 场景标签

`OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: **Paperless-AI** analyzes your documents and fills in title, tags, correspondent, document type, date and custom fie
> L13: AI providers: OpenAI, Anthropic (Claude), **Ollama (fully local)**, Azure OpenAI and every OpenAI-compatible API (D
> L23: - **OCR** – reads scans and photos locally with PaddleOCR (CPU or NVIDIA GPU) before the analysis; optionally lays 

## 星数曲线

```mermaid
xychart-beta
    title "clusterzx/paperless-ai 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6179 --> 6372
    line [6195, 6205, 6209, 6211, 6213, 6220, 6234, 6244, 6249, 6257, 6265, 6272, 6276, 6283, 6285, 6291, 6295, 6302, 6306, 6313, 6320, 6322, 6328, 6343, 6353, 6352, 6356]
```

2026-12-03 6,195 → 2027-01-01 6,356（+161）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f3bc6e6b20b2` · [字段定义](../../DATASET.md)*
