# clusterzx/paperless-ai

⭐ 6,343 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/clusterzx/paperless-ai) · [官网](https://clusterzx.github.io/paperless-ai/) · 个人维护

**为 Paperless-ngx 文档库自动补全元数据并支持对话问答的 AI 工具**

文档管理系统工具，分析文档并自动填写标题、标签、往来方、文档类型、日期和自定义字段；支持通过自然语言询问整个档案库并给出带来源引用的回答。可作为 Paperless-ngx 2.x/3.x 的扩展运行，也可用内置档案库独立运行。OCR 部分使用本地 PaddleOCR（CPU 或 NVIDIA GPU）处理扫描件；提供 MCP 服务器供 Claude 等 agent 调用文档操作。通过 Docker Compose 部署，Web 界面在 3000 端口，README 提示需在本地网络或认证代理后运行。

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

- 自动为文档填写标题、标签、往来方、类型、日期等元数据
- 自然语言问答档案库，答案附来源引用，支持混合关键词与向量搜索
- 本地 PaddleOCR（CPU/NVIDIA GPU）读取扫描件并生成可搜索 PDF
- 提供 MCP 服务器接口供外部 agent 搜索、读取、修改文档

## 适用场景

- 自动整理 Paperless-ngx 中新文档的元数据分类
- 用自然语言查询个人/家庭文档档案（合同、账单、保险）
- 扫描件本地 OCR 转为可搜索 PDF
- 让外部 AI agent 通过 MCP 操作文档库

## 场景标签

`OCR` `文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: **Paperless-AI** analyzes your documents and fills in title, tags, correspondent, document type, date and custom fie
> L13: AI providers: OpenAI, Anthropic (Claude), **Ollama (fully local)**, Azure OpenAI and every OpenAI-compatible API (D
> L24: - **Built-in archive** – run without Paperless-ngx: upload, watch folders, e-mail, WebDAV, phone; PDFs, images, tex

## 星数曲线

```mermaid
xychart-beta
    title "clusterzx/paperless-ai 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6157 --> 6343
    line [6172, 6176, 6182, 6189, 6195, 6205, 6209, 6211, 6213, 6220, 6234, 6244, 6249, 6257, 6265, 6272, 6276, 6283, 6285, 6291, 6295, 6302, 6306, 6313, 6320, 6322, 6328]
```

2026-11-28 6,172 → 2026-12-27 6,328（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `437eacc0002a` · [字段定义](../../DATASET.md)*
