# Marker-Inc-Korea/AutoRAG

⭐ 6,108 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](https://dazziapp.com) · 组织维护 · 中文 README

**本地自我调优的个人文档 RAG：检索 PDF、邮件与聊天记录**

本地优先的 RAG 引擎，索引用户机器上的 PDF/Office/HWP、音视频、邮件（Gmail/IMAP）、云盘、Slack/Discord/Telegram 等消息源及 coding sessions。核心机制：搜索日志存入本地 SQLite，据此在端上微调 WASM XGBoost Learning-to-Rank 排序器与可选的 Query-LoRA 适配器（零重嵌入），并合并 SPLADE 稀疏检索、本地 EmbeddingGemma 向量与重排。通过 MCP server 接入各类 agent 客户端，也可作 CLI/TUI/TypeScript SDK 独立使用。无 Docker，回答默认在 OS 只读沙箱中运行；另有 macOS/Windows 桌面应用 Dazzi。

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

- 基于本地搜索日志端上微调 WASM XGBoost LTR 与零重嵌入 Query-LoRA
- 混合检索：SPLADE 稀疏检索 + 本地 EmbeddingGemma 向量 + 重排 + 解析镜像 grep
- 通过 MCP server 接入 Claude Code、Cursor、Gemini CLI 等 agent 客户端
- 回答在 OS 级只读沙箱运行，接入 Ollama/llama.cpp 可完全离线

## 适用场景

- 在自己的电脑上语义检索 PDF、Office、HWP 与音视频文件
- 让 coding agent 直接搜索我的邮件、Slack/Discord 聊天记录
- 给团队内部文档建一个随使用越来越准的本地知识库
- 从 Telegram/Discord/WhatsApp 直接向自己的电脑提问

## 场景标签

`RAG` `文档问答` `微调` · 领域:知识与检索

## 证据(README 行号)

> L8:  Local RAG that overfits to your files, emails &amp; chats via on-device small-model fine-tuning.
> L33: **AutoRAG is self-evolving RAG built to intentionally overfit retrieval to *your* documents and *your* queries.** A
> L91: Works on **macOS, Linux, and Windows** (`>= 8 GB RAM`, Node `>= 24` or Bun `>= 1.2`). **No Docker. No cloud upload.

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5936 --> 7118
    line [6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020, 6335, 6367, 6401, 6413, 6034, 6103, 6116, 6100, 6108]
```

2026-11-27 6,224 → 2026-12-26 6,108（-116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c94ef4b1ef90` · [字段定义](../../DATASET.md)*
