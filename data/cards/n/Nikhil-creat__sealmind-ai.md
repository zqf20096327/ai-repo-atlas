# Nikhil-creat/sealmind-ai

⭐ 4 · JavaScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/Nikhil-creat/sealmind-ai) · [官网](https://sealmind-ai.vercel.app) · 个人维护

**开源 AI 电子签与合同智能平台：签署、风险分析、合同检索**

浏览器内签署 PDF（pdf.js + pdf-lib），并提供 AI 条款风险分析、义务识别与修改建议，SHA-256 封缄证书。合同库支持自然语言检索（TF-IDF 词法检索）与版本 diff 加 AI 解释。API 层部署于 Vercel functions，自动检测 Groq/Gemini API key 并做模型选择与降级；backend/ 提供含 Postgres+pgvector、Redis 的 Docker Compose 与 Prisma schema 作为完整平台第一阶段。README 标明 Agents 与 pipeline 为演示，CNN 伪造检测与 pgvector RAG 属路线图，非法律建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内签署 PDF 并生成 SHA-256 封缄证书
- AI 条款风险、义务与红线建议分析
- Groq/Gemini 自动检测与模型回退
- 可安装 PWA，支持离线缓存

## 适用场景

- 在浏览器完成 PDF 签署并留存审计证书
- 用自然语言检索合同库并比较版本差异
- 审查合同条款风险与义务条款

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L2: **Sign with intelligence.** An open-source, AI-native e-signature and contract-intelligence platform: sign PDFs in t
> L9: - Risk lab: AI clause risk, obligations and suggested redline; PDF text extraction; SHA-256 seal
> L24: Vault search is word-based, not embeddings. Agents and pipeline are demos. The full CNN forgery service, pgvector R

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/sealmind-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `05efd7ee7c2a` · [字段定义](../../DATASET.md)*
