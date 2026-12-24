# Marker-Inc-Korea/AutoRAG

⭐ 6,100 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](https://dazziapp.com) · 组织维护 · 中文 README

**本地自适配 RAG：为个人文件、邮件与聊天提供可进化的检索**

本地运行的检索增强工具，索引 PDF、Office/HWP、音视频、邮件、Slack/Discord 等聊天与编码会话，无需 Docker 与云端上传。核心机制是把日常搜索记录写入本地 SQLite，在本机训练 WASM XGBoost Learning-to-Rank 排序器与零重嵌入 Query-LoRA 适配器，使检索随使用逐步适配个人语料。可通过 MCP server 接入各类编码代理客户端，也可在终端独立运行，另提供 macOS/Windows 桌面应用 Dazzi。旧版 Python RAG AutoML 工具移至 legacy/ 目录维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于本地 SQLite 搜索日志在机训练 LTR 排序器与 Query-LoRA 适配器
- SPLADE 稀疏检索、本地 EmbeddingGemma 2 向量与重排序的混合检索
- 支持 PDF/Office/HWP/音视频/邮件/Slack/Discord/Notion 等多源原地索引
- 以 MCP server 形式接入 Claude Code、Cursor、Gemini CLI 等客户端

## 适用场景

- 在本机对个人文档、邮件和聊天记录做语义搜索
- 给编码代理客户端接入本地文件检索能力
- 对含韩文 HWP 文档的本地资料库建立索引
- 用 Telegram/Discord/WhatsApp 远程查询本机文件

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8:  Local RAG that overfits to your files, emails &amp; chats via on-device small-model fine-tuning.
> L91: Works on **macOS, Linux, and Windows** (`>= 8 GB RAM`, Node `>= 24` or Bun `>= 1.2`). **No Docker. No cloud upload.
> L95: Works with **Claude Code, Claude Duet, OpenCode, Codex, Cursor, Gemini CLI, Hermes**, and any MCP-compatible client

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5936 --> 7118
    line [6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020, 6335, 6367, 6401, 6413, 6034, 6103, 6116]
```

2026-11-25 6,258 → 2026-12-24 6,116（-142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `a432130305e3` · [字段定义](../../DATASET.md)*
