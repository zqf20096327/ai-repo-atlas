# Marker-Inc-Korea/AutoRAG

⭐ 6,380 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](https://dazziapp.com) · 组织维护 · 中文 README

**面向个人/团队文件的本地自进化 RAG 检索引擎**

对本地文件、邮件、聊天记录做检索的 RAG 引擎：解析 PDF/Office/HWP/音视频/Gmail/Slack/Discord 等来源并建立本地镜像索引，结合 SPLADE 稀疏检索、本地向量与重排序，把每次搜索写入本地 SQLite 日志，据此在设备端训练 WASM XGBoost LTR 排序器与可选 Query-LoRA 适配器，使检索随使用不断适配个人语料。通过 MCP server 接入 Claude Code、Cursor、Gemini CLI 等 agent 客户端，也可经 CLI/TUI/TypeScript SDK 独立运行；支持 Ollama/llama.cpp 实现完全离线。需 Node≥24 或 Bun≥1.2，无需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 搜索日志驱动的端侧微调：WASM XGBoost LTR + 零重嵌入 Query-LoRA
- 覆盖文档/表格/音视频/邮件/10+ 消息源的本地镜像索引
- 以 MCP server 接入任意 MCP 兼容客户端，亦可 CLI/TUI 独立运行
- OS 内核只读沙箱内两阶段核验回答，支持 100% 离线执行

## 适用场景

- 让 Claude Code 等 coding agent 直接检索我的本地文档与聊天记录
- 在不上传云端的前提下对个人文件、邮件做语义搜索问答
- 对重复命名的多版本文档自动折叠并引用最新版本
- 在终端里对本地语料做带编号来源的交互式搜索

## 场景标签

`RAG` `语义搜索` `微调` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L95: Works with **Claude Code, Claude Duet, OpenCode, Codex, Cursor, Gemini CLI, Hermes**, and any MCP-compatible client
> L159: |**MCP Server**|Give Claude Code, Claude Duet, OpenCode, Codex, Cursor, Gemini CLI &amp; Hermes eyes on your files
> L162: |**TypeScript SDK**|Embed the librarian or custom `RetrievalMethod`s in your app|TypeScript API|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5936 --> 7118
    line [6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020, 6335, 6367, 6401, 6413, 6034, 6103, 6116, 6100, 6108, 6086, 6160, 6380]
```

2026-12-01 6,153 → 2026-12-31 6,380（+227）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `41de0fd68cd8` · [字段定义](../../DATASET.md)*
