# DevSkillsIT/Skills-MCP-Sankhya-Ajuda

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-05-28 · [GitHub](https://github.com/DevSkillsIT/Skills-MCP-Sankhya-Ajuda) · [官网](https://www.skillsit.com.br) · 组织维护 · 中文 README

**将 Sankhya ERP 帮助中心与社区问答库变为 MCP 可检索资源的检索服务**

Skills IT 开发的 MCP 服务器，索引 Sankhya ERP 的两个公开知识库（帮助中心 6,125 篇文章、社区 7,619 条问答帖），以 PostgreSQL+pgvector 存储，提供 RRF 混合检索（语义+PT-BR 全文）与跨源统一检索，暴露 11 个只读工具、6 个资源与 4 个预设工作流。支持 Claude Desktop、Claude Code、Cursor、VS Code Copilot、ChatGPT 等 MCP 客户端接入，嵌入生成可选本地 vLLM、OpenAI 或纯 FTS 无成本模式，支持 Docker 或 PM2 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RRF 混合检索（pgvector 语义 + PT-BR FTS with unaccent）与跨源统一检索
- 11 个只读工具、6 个资源、4 个预设工作流提示
- EMBEDDING_PROVIDER 切换：本地 vLLM / OpenAI / none（零成本 FTS-only）
- 每日定时 ETL 同步，SHA256 变更检测

## 适用场景

- 技术支持人员在 Claude/Cursor 里快速查错误码与解决方案
- 将 Sankhya 知识库接入 Slack/Teams/LangChain 集成
- 零成本本地部署纯全文检索服务

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: > **Servidor MCP (Model Context Protocol)** que torna pesquisáveis **duas bases públicas** do ERP **Sankhya** — o *
> L40: Este servidor permite que assistentes de IA (**Claude Desktop, Claude Code, Cursor, VS Code Copilot, ChatGPT/OpenAI
> L103: |**Fase 2 — MCP Server**|Expõe tools/resources/prompts MCP via HTTP|Node 22 LTS, TypeScript 5, MCP SDK ≥ 1.18, Exp

## 星数曲线

```mermaid
xychart-beta
    title "DevSkillsIT/Skills-MCP-Sankhya-Ajuda 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-20"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-13 10 → 2026-12-20 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f9debe7affca` · [字段定义](../../DATASET.md)*
