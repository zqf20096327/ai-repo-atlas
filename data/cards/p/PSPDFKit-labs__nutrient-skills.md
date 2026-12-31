# PSPDFKit-labs/nutrient-skills

⭐ 18 · Python · 推送 2026-12-30 · [GitHub](https://github.com/PSPDFKit-labs/nutrient-skills) · [官网](https://www.nutrient.io/) · 组织维护

**让 AI agent 使用 Nutrient 文档 API/SDK 的技能包**

为 AI agent 提供 Nutrient 文档处理能力的技能集合，覆盖文档生成/转换/OCR/签名、数据提取、RAG 摄入（带溯源 JSONL 分块）、无障碍 PDF 标签化、PDF 转 Markdown/文本与关键词检索，以及 14 个 Web/移动/服务端 SDK 技能。部分技能（转 Markdown/文本/查询）通过本地 CLI 运行，标准转换免费无需账号；Vision 模式需 Nutrient 账号或 API key。提供 npx、插件市场、Pi 与手动克隆四种安装途径，兼容 Claude Code、Codex、Cursor、Gemini CLI 等 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- grounded-rag-ingestion 技能输出带溯源信息的 JSONL 分块（元素类型、页码、bbox、置信度）
- 本地 CLI 转换不上传 PDF 与输出文件，标准转换免费且可在容器/CI 使用
- 支持 npx skills、Claude Code/Codex 插件市场、Pi 及手动克隆安装
- 同一技能包兼容 Claude Code、Codex、Cursor、Gemini CLI 等 35+ agent

## 适用场景

- 在对话式 agent 中处理 PDF：转换、OCR、签名、脱敏
- 为 RAG 管道批量摄入文档并保留溯源
- 在自研应用中按 Nutrient SDK 技能开发文档处理功能

## 场景标签

`RAG` `OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: AI agent skills for Nutrient APIs and SDKs. Works with Claude Code, Codex, Pi, Cursor, Gemini CLI, and other agents.
> L26: |`nutrient-dws`|`document-processor-api`|Generate, convert, assemble, OCR, redact, sign, archive, and optimize docu
> L36: |`nutrient-sdk-dev`|14 SDK skills|Build with Nutrient SDKs — Web Viewer, Document Authoring, mobile (iOS/Android/Re

## 星数曲线

```mermaid
xychart-beta
    title "PSPDFKit-labs/nutrient-skills 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c4c98daf7c1b` · [字段定义](../../DATASET.md)*
