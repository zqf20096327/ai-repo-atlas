# gymaira1990-jpg/Mnemosyne-OS

⭐ 31 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/gymaira1990-jpg/Mnemosyne-OS) · [官网](https://g-cat.cn) · 个人维护 · 中文 README

**给 AI agent 的自托管长期记忆系统，对话编目为可溯源卡片**

面向长时运行 agent 的自托管记忆服务：每轮对话按规则抽取为带档案号、实体、证据行与原文指针（sid）的编目卡片，零 LLM token 生成结构；检索将精确/关键词/时间/语义四通道在服务端一次调用内融合打分；档案号→卡片→原文实现两跳溯源。服务端含 polish/dedupe/diary/gap-sweep 四个 cron 任务，重复项只降权标记不删除。栈为 PostgreSQL 16 + pgvector + FastAPI，提供 REST API、Python SDK、MCP 与 Hermes 记忆 provider（14 工具）；更换嵌入模型需全量重建索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则抽取生成编目卡（档案号/实体/证据/原文指针），结构化零 LLM token
- 四通道检索（精确/关键词/时间/语义）服务端一次调用融合
- 档案号→卡片→sid→原始对话的两跳溯源
- Hermes provider、REST API、Python SDK、MCP 多种接入方式

## 适用场景

- 为长期运行的 agent 保存可回溯的对话记忆
- 需要区分真实记忆与幻觉的 agent 场景
- 服务端定时自动整理、去重并生成每日日记
- 自托管私有记忆服务（局域或 passkey 登录站点）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A memory operating system for AI agents
> L118: Hermes memory provider (14 tools appear after one config line), REST API, Python SDK, MCP server.
> L119: Any OpenAI-compatible endpoint: swap `EMBED_MODEL` / `LLM_MODEL_LITE` / `LLM_MODEL_PRO` — no code changes.

## 星数曲线

```mermaid
xychart-beta
    title "gymaira1990-jpg/Mnemosyne-OS 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-20", "2026-12-22"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 31]
```

2026-11-23 31 → 2026-12-22 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e2d50875dbcc` · [字段定义](../../DATASET.md)*
