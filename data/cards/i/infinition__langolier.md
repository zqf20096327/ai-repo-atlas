# infinition/langolier

⭐ 10 · Rust · MPL-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/infinition/langolier) · [官网](https://infinition.github.io/langolier/) · 个人维护

**本地知识工作室：索引文档代码音视频，带引用问答**

以 Rust + Tauri 2 + React 构建的桌面应用，索引本地文档、代码、视频与语音笔记，基于 SQLite 的混合检索（FTS5 BM25 + 向量 + RRF 融合，可选 judge 模型重排）生成带编号引用的回答，语料不支撑时声明弃答而非编造。同一二进制可 headless 运行为 chatbot 服务器，助手可导出为独立聊天机器人并通过 Docker 部署。支持 Telegram bridge、loopback 本地 API、菜单栏后台运行。限制：macOS 构建为 ad hoc 签名，模型 API key 以明文存于应用数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 混合检索：BM25 + 稠密向量 + RRF 融合，可选 LLM 重排与弃答阈值
- 内置 llama.cpp 引擎（Apple Silicon Metal），并提供 Apple FoundationModels 与 Ollama 可选引擎
- 视频/音频经 whisper.cpp 转写为可检索文本
- 助手导出为 .langolier 包，可部署为独立 chatbot（本地/Docker），更新包 30 秒内生效

## 适用场景

- 在本地私有语料上构建带引用来源的问答知识库
- 把助手导出部署成 Docker 聊天机器人或 Telegram bot
- 通过 Siri/Shortcuts 以本地 API 查询个人记忆库
- 监控 NAS 或挂载目录，自动摄取新增文档

## 场景标签

`聊天机器人` `知识库管理` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L5: **A local knowledge studio. Feed it documents, code, videos and voice notes, ask questions, get answers with citatio
> L17: Langolier indexes what you already own and answers from it. Retrieval runs on SQLite: BM25 for words, vectors for m
> L19: The desktop app is Rust plus Tauri 2 with a React front end. The same binary also runs headless as a chatbot server

## 星数曲线

```mermaid
xychart-beta
    title "infinition/langolier 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2746bf4c2bb3` · [字段定义](../../DATASET.md)*
