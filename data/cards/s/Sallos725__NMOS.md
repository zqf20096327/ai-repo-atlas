# Sallos725/NMOS

⭐ 10 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Sallos725/NMOS) · [官网](https://github.com/Sallos725/NMOS/releases) · 个人维护 · 中文 README

**给 PocketRisu 角色扮演聊天加本地长期记忆的 sidecar**

本地运行的 sidecar 服务（Docker 或免安装便携包，内含 PostgreSQL 16），为 PocketRisu（RisuAI 分支）的长对话维护不可变聊天历史；在每次生成回复前注入预算受限的记忆包，包含词法/可选语义检索的摘录、规则解析的状态值，以及后台用可选 LLM 抽取的事实（含出处与历史）。通过 RisuAI V3 插件 API 接入，提供面板查看存储与注入内容，支持备份、回滚与 NMOS Archive 导出。独立项目，与 PocketRisu/RisuAI 无隶属关系，处于 beta 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 不可变本地聊天历史 + 预算受限的记忆包注入
- 摘录/状态/事实三层记忆：事实抽取需自选 LLM，摘录与状态无需模型
- Docker 或 Windows/macOS/Linux 便携包部署，数据目录与升级/回滚机制完整
- NMOS Archive 导出与数据库迁移、CI 旧库升级测试

## 适用场景

- 长篇角色扮演聊天中让模型记住上下文窗口外的前情
- 本地保存并审计聊天记忆的来源与历史
- 离线或本地 LLM 环境下运行记忆服务

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L17: Long chats fall out of the model's context window. NMOS keeps an **immutable history** of your chat in a local
> L25: |🧠 **Facts**|where people are, who knows what, promises, relationships — with history and provenance, extracted in 
> L55: - Optional: an OpenAI-compatible LLM endpoint (Ollama, OpenRouter, vLLM, LM Studio…) for facts, and an

## 星数曲线

```mermaid
xychart-beta
    title "Sallos725/NMOS 星数(近 5 点)"
    x-axis ["2026-10-18", "2026-10-26", "2026-11-06", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 11
    line [7, 8, 7, 10, 10]
```

2026-10-18 7 → 2026-12-31 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `70325a72c7a0` · [字段定义](../../DATASET.md)*
