# Nikhil-creat/visionanalyst

⭐ 3 · Python · 推送 2026-10-31 · [GitHub](https://github.com/Nikhil-creat/visionanalyst) · [官网](https://nikhil-creat.github.io/visionanalyst/) · 个人维护

**面向企业的浏览器端 AI 分析工作台：聊天、RAG 与数据工作流**

由 Streamlit 后端与静态前端组成的 AI 工作台：提供流式 Groq/Gemini 聊天（语音输入输出、RAG 引用、PII 掩码、注入防护、限流）、BM25 知识库、Vision Inspector（本地分析 + Gemini vision）、幻觉检查实验区、RBAC 与 SHA-256 审计链、实时遥测与 PWA。Data Workspace 支持 CSV 文件/URL/WebSocket 输入，经计划、置信门控、自愈执行后可导出 CSV/Excel/JSON/Markdown/PDF/PNG。前端经 GitHub Pages 部署，后端用 pip 安装依赖后以 streamlit 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 Groq/Gemini 聊天：语音输入输出、RAG 引用、PII 掩码、注入防护
- Data Workspace：CSV/URL/WebSocket 输入到多格式导出的分析流水线
- 按密钥前缀自动识别 provider（gsk_→Groq、AIza→Gemini），failover 并支持本地 Ollama
- RBAC、SHA-256 审计链、遥测与 OTLP 风格 trace 导出

## 适用场景

- 在浏览器里通过对话分析 CSV 数据并导出报告
- 用带引用和 PII 掩码的 RAG 问答查询知识库
- 用 Vision Inspector 做本地图像分析并配合 Gemini vision

## 场景标签

`RAG` `文档问答` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Backend: see backend/ (Streamlit, tests, Docker). Run: cd backend && pip install -r requirements.txt && streamlit ru
> L4: Features: AES-GCM key vault, video hero, neural-mesh background, ⌘K command palette, orchestration graph, streaming 

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/visionanalyst 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cf928fa3e546` · [字段定义](../../DATASET.md)*
