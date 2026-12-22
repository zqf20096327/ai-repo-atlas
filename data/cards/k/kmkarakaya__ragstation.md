# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管的本地优先多租户 RAG 服务器，为文档提供检索与答案**

以服务器形式运行的自托管检索增强生成后端：上传或读取本地文件夹中的文档（TXT/PDF/DOCX 等十余种格式，可选 OCR），内置 EmbeddingGemma 嵌入模型、可选重排序器与混合检索，通过 REST API、MCP 协议向应用、脚本或 AI 助手返回带来源的片段；可选接入任意 OpenAI 兼容聊天模型生成基于文档的答案。面向企业团队、开发者与个人用户，提供 Web 管理面板、用户角色、访问密钥与审计日志，向量可存于 Chroma、PostgreSQL、Qdrant 或 Weaviate，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 collection 管理，每个 collection 可配独立嵌入模型与访问密钥
- 内置 EmbeddingGemma 嵌入模型与可选多语言重排序器，CPU 上运行
- 支持 OCR（Tesseract）读取扫描 PDF 与图片，最多五种语言
- 通过 REST API 与 MCP 协议接入应用和 AI 助手

## 适用场景

- 在企业服务器上对手册、政策、产品文档做检索问答
- 为聊天机器人或内部工具提供文档检索后端
- 让 AI 助手或 agent 通过 MCP 检索本地文档库
- 个人在本地电脑搜索自己的文档收藏

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L25: - **Written answers, grounded in your documents (Optional).** Connect any OpenAI-compatible chat model; answers use
> L35: - **Users and roles.** Sign-in with viewer, operator and admin roles, a one-time setup code for the first admin, pr

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22"]
    y-axis "stars" 23 --> 52
    line [25, 28, 29, 35, 41, 50, 50]
```

2026-12-07 25 → 2026-12-22 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2ec57589dedb` · [字段定义](../../DATASET.md)*
