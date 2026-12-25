# aru-labs/lossless-memory

⭐ 176 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aru-labs/lossless-memory) · [官网](https://note.com/aru_log) · 个人维护 · 中文 README

**个人 AI 的无损长期记忆层：不摘要、留全文、全加时间戳**

本地的、基于文件的 AI 长期记忆层：对话逐轮转换为七字段记录存入每日 JSONL 原始日志，其上构建 SQLite FTS5 精确检索与 sqlite-vec 语义检索索引，全部索引以时间为第一轴（Temporal Backbone），可按"昨晚、关于预算"这类时间+词语组合查询并按时间序返回原文。另含 LLL 当前话题索引，用于每轮注入模型上下文；可导入 Claude Code、Codex 等会话日志。设计为单人单机使用，无服务器无云。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原始日志为唯一事实来源，不做任何摘要，索引可随时删除重建
- 时间优先检索：时间短语先缩小范围，词语在范围内排序
- SQLite FTS5（日英 bigram 分词）+ sqlite-vec 语义检索
- 支持导入 Claude Code/Codex 会话为统一格式并回溯原文

## 适用场景

- 给每天对话的同一个 AI 助手保存可回溯的完整对话历史
- 按时间与措辞查找过去的对话并核对原文
- 跨会话保持 AI 的话题与身份上下文（LLL 注入）
- 本地导入整理 Claude Code/Codex 会话日志

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L146: - A local, file-based long-term memory layer: JSONL logs + SQLite (FTS5 for exact search, sqlite-vec for semantic 
> L129: **Lossless long-term memory for a personal AI — never summarize, keep every line, and put a timestamp on everythin
> L43: COREGRAM is the system I use every day at home to bring AI agents from different companies together as a team. This

## 星数曲线

```mermaid
xychart-beta
    title "aru-labs/lossless-memory 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-28", "2026-12-24", "2026-12-25"]
    y-axis "stars" 171 --> 177
    line [172, 173, 174, 175, 176, 176]
```

2026-11-18 172 → 2026-12-25 176（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6b752a98264c` · [字段定义](../../DATASET.md)*
