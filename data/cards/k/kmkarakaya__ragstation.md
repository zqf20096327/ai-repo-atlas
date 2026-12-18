# kmkarakaya/ragstation

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kmkarakaya/ragstation) · 个人维护

**自托管的 LLM 无关 RAG 服务器：文档检索与有据回答**

以 Docker 部署的自托管检索服务器：上传 TXT/PDF/DOCX/XLSX 等文档或只读索引本地文件夹，按集合（collection）管理文档、索引与嵌入模型；内置 EmbeddingGemma 在 CPU 上运行，检索返回片段及来源位置与距离。可选接入任意 OpenAI 兼容聊天模型生成仅基于检索片段的有据回答，可选开启重排序与混合检索。带 Web 管理面板、用户角色、访问密钥与审计日志，供企业、开发者和个人部署在自己的机器或服务器上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 EmbeddingGemma 嵌入模型在 CPU 运行，首次使用时下载
- 多集合隔离管理，每集合可配独立嵌入模型与系统提示词
- 混合检索、重排序、相邻片段合并均为可选项，无需重建索引
- REST API + OpenAPI 文档，附 Web 聊天小部件与多语言示例代码

## 适用场景

- 在公司服务器上对自己的手册、政策与产品文档做检索问答
- 为自己的文档库搭建本地优先的聊天机器人或支持组件
- 把本地文件夹接入 AI 助手做只读检索且不改动原文件

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: An LLM-agnostic retrieval server that finds the evidence in your documents. Run it on your own computer or server an
> L30: - **Ready for your app or website.** Per-collection access keys (read only, allowed websites, their own request lim
> L37: - **One command to run.** `docker compose up -d` starts RAGStation and Chroma (amd64 and arm64), and a sample colle

## 星数曲线

```mermaid
xychart-beta
    title "kmkarakaya/ragstation 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 23 --> 52
    line [25, 28, 29, 35, 41, 50, 50]
```

2026-12-07 25 → 2026-12-18 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `2d7e13b3cf03` · [字段定义](../../DATASET.md)*
