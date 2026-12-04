# clusterzx/paperless-ai

⭐ 6,205 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/clusterzx/paperless-ai) · [官网](https://clusterzx.github.io/paperless-ai/) · 个人维护

**为 Paperless-ngx 或独立文档库自动打标归档并支持问答的工具**

Paperless-AI 分析文档并自动填写标题、标签、通信方、文档类型、日期与自定义字段，支持自然语言就整个档案库提问并给出带出处的回答。可作为 Paperless-ngx（2.x/3.x）的扩展运行，也可用内置档案独立运行（上传、文件夹监听、邮件、WebDAV）。内置 PaddleOCR 本地 OCR 处理扫描件，支持写入可搜索 PDF；提供 MCP 服务器供 agent 检索和操作文档、工作流规则、日历订阅、备份恢复、双因素认证与单点登录。通过 Docker Compose 部署，配置向导选择 AI 提供方与处理选项。README 说明本项目为个人业余项目，v4 大部分代码由 AI 编码工具辅助完成。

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

- 自动填写文档元数据：标题、标签、通信方、类型、日期与自定义字段
- 自然语言档案问答，混合关键词与向量检索，回答附出处
- PaddleOCR 本地 OCR（CPU 或 NVIDIA GPU），可生成可搜索 PDF
- MCP 服务器供 Claude、Hermes、OpenCode 等 agent 搜索/读取/修改文档

## 适用场景

- 自动为扫描文档打标签和分类，免去手动整理
- 用自然语言查询整个档案库，如查找某份合同的签署时间
- 在完全本地环境下（Ollama）处理敏感文档
- 从 Paperless-ngx 迁移或与其配合使用，保留文档 ID

## 场景标签

`OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: **Paperless-AI** analyzes your documents and fills in title, tags, correspondent, document type, date and custom fie
> L19: - **Ask your archive** – questions in plain language, hybrid keyword and vector search, answers with sources
> L22: - **AI agents (MCP)** – an MCP server for Claude, Hermes, OpenCode and other agents: search, read, ask, change and 

## 星数曲线

```mermaid
xychart-beta
    title "clusterzx/paperless-ai 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5956 --> 6227
    line [5986, 5988, 5978, 5992, 5991, 6008, 6015, 6021, 6023, 6031, 6033, 6099, 6133, 6137, 6142, 6146, 6151, 6160, 6167, 6168, 6172, 6176, 6182, 6189, 6195, 6205]
```

2026-11-01 5,986 → 2026-12-04 6,205（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c9c0acd71266` · [字段定义](../../DATASET.md)*
