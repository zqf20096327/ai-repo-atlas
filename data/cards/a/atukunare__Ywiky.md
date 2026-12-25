# atukunare/Ywiky

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/atukunare/Ywiky) · 个人维护

**把聊天中粘贴的文本/链接存为可检索 wiki 的 agent 技能**

一个以 SKILL.md 为载体的 agent 技能：当用户在聊天中粘贴链接或文本时，按“验证（HTTP 状态/重定向、区分广告）→ 分类 → 翻译/摘要 → 保存为精炼笔记 → 时效项入本地提醒队列”的流程执行，把内容沉淀为 Markdown wiki 知识库供 agent 做 RAG 检索。零外部依赖，仅需 curl 与 Python 标准库，适用于 Claude Code、Codex、Cursor、Hermes 等 agent；另提供可选的 Slack/Discord/Telegram/ntfy 通知与 Grok Bot 社区模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 链接验证、广告过滤、翻译摘要后保存为 wiki 笔记的固定流程
- 零外部依赖：curl + Python 标准库，无需 pip/npm 安装
- wiki 作为 RAG 知识通道：pattern 搜索与 knowledge-base-map 快速映射
- 时效性条目本地提醒队列，可扩展 Slack/Discord/Telegram/ntfy

## 适用场景

- 让编码 agent 记住我贴进聊天的链接与资料
- 团队把零散资料沉淀为可检索的知识库
- 对带截止日期/风险类条目获得本地提醒

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: > **Ywiky** turns chat-pasted text and links into a **verified, translated, searchable** wiki knowledge base — a per
> L19: OpenHuman and other big harnesses build entire apps to solve this. This skill solves the *essential* part in ~50KB:
> L100: ### RAG (agents using the wiki as a knowledge channel)

## 星数曲线

```mermaid
xychart-beta
    title "atukunare/Ywiky 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-19 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2ed9bb44c36b` · [字段定义](../../DATASET.md)*
