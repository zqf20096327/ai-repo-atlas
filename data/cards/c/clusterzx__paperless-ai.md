# clusterzx/paperless-ai

⭐ 6,211 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/clusterzx/paperless-ai) · [官网](https://clusterzx.github.io/paperless-ai/) · 个人维护

**为 Paperless-ngx 文档自动打标签并支持全库问答**

分析文档并自动填写标题、标签、往来方、文档类型、日期与自定义字段，并支持用自然语言对整个文档库提问，回答附带来源引用。可作为 Paperless-ngx 2.x/3.x 的扩展运行，也可用内置档案独立运行（支持上传、文件夹监视、邮件、WebDAV 等方式获取文档）。本地 OCR 采用 PaddleOCR（CPU 或 NVIDIA GPU），AI 处理支持定时或由 Paperless-ngx 工作流触发，另提供 MCP server 供外部 agent 操作文档。通过 Docker Compose 部署，安装时经设置向导配置。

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

- 自动填写文档元数据（标题、标签、往来方、类型、日期、自定义字段）
- 自然语言全库问答，混合关键词与向量检索，答案附来源引用
- PaddleOCR 本地 OCR（CPU/NVIDIA GPU），可生成可搜索 PDF
- 提供 MCP server，支持 Claude 等外部 agent 检索和修改文档

## 适用场景

- 自动为新扫描文档补全标题和分类标签
- 用提问方式查找签署过的合同或账单金额
- 不依赖 Paperless-ngx，独立搭建文档管理并接入本地模型

## 场景标签

`OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: **Paperless-AI** analyzes your documents and fills in title, tags, correspondent, document type, date and custom fie
> L19: - **Ask your archive** – questions in plain language, hybrid keyword and vector search, answers with sources

## 星数曲线

```mermaid
xychart-beta
    title "clusterzx/paperless-ai 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 5955 --> 6234
    line [5978, 5992, 5991, 6008, 6015, 6021, 6023, 6031, 6033, 6099, 6133, 6137, 6142, 6146, 6151, 6160, 6167, 6168, 6172, 6176, 6182, 6189, 6195, 6205, 6209, 6211]
```

2026-11-06 5,978 → 2026-12-06 6,211（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a0df896a94ab` · [字段定义](../../DATASET.md)*
