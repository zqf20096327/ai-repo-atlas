# Zipstack/unstract

⭐ 7,504 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Zipstack/unstract) · [官网](https://unstract.com) · 组织维护

**面向企业与 ETL 场景的 LLM 文档结构化抽取平台**

Unstract Document Studio 是一个以 LLM 驱动非结构化数据抽取的平台：用自然语言提示定义抽取 schema（Prompt Studio），输入 PDF/图片/Office 文档等，输出结构化 JSON，可部署为 REST API 或 ETL 管道。支持多家 LLM 提供商、多种向量库与文本抽取器，内置 MCP Server 与 n8n 节点。面向金融、保险、医疗、KYC/合规等团队。以 Docker Compose 部署为主，另提供托管云与企业版（LLMChallenge 双模型校验、HITL 审核界面、SSO/RBAC、SOC 2 等认证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt Studio 用自然语言定义文档抽取 schema
- REST API 与 ETL 管道两种交付方式，输出结构化 JSON
- 多 LLM 提供商适配表（OpenAI/Anthropic/Bedrock/Ollama/Gemini 等）
- MCP Server 可连接 Claude 等 AI agent

## 适用场景

- 把发票、保单、KYC 文档批量抽取为结构化数据入仓
- 将文档抽取封装为 API 给业务系统调用
- 用 n8n 自动化工作流中嵌入文档抽取节点
- 从 S3/GCS/Google Drive 拉取文件写入 Snowflake/BigQuery 等数仓

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: Unstract Document Studio uses LLMs to extract structured JSON from documents — PDFs, images, scans, you name it. De
> L55: **ETL Pipeline** — Pull documents from a folder, process them, load to your warehouse. Docs →
> L125: ### LLM Providers

## 星数曲线

```mermaid
xychart-beta
    title "Zipstack/unstract 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7427 --> 7505
    line [7433, 7441, 7443, 7445, 7448, 7450, 7455, 7457, 7459, 7461, 7463, 7465, 7467, 7474, 7480, 7483, 7485, 7488, 7493, 7494, 7499, 7499]
```

2026-11-08 7,433 → 2026-12-08 7,499（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b529e34e2add` · [字段定义](../../DATASET.md)*
