# atukunare/Ywiky

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/atukunare/Ywiky) · 个人维护

**把聊天中的链接/文本沉淀为可验证、可翻译、可检索的 wiki 知识库，供 agent 复用**

以 Agent Skills 形式发布的知识管理技能：用户在聊天中粘贴链接并说 save，agent 按 SKILL.md 流程验证链接（HTTP 状态/重定向）、分离广告、翻译摘要为目标语言后写入本地 Markdown wiki，时效性条目进入本地提醒队列。零第三方依赖，仅需 curl 与 Python 标准库；提供三种执行模式适配无 shell、仅 URL 抓取、完整 CLI 三类 agent，并支持定时 cron 将 inbox 合并进主题文件供 RAG 检索。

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

- 链接到达即验证（HTTP 状态、重定向）并过滤广告内容
- 内容翻译/摘要为蒸馏笔记存入结构化 Markdown wiki
- 本地优先提醒队列，可选接入 Slack/Discord/Telegram/ntfy
- 三种执行模式适配无 shell / 仅 URL / 完整 CLI 的 agent

## 适用场景

- 把聊天里随手粘贴的链接自动存档成个人知识库
- 让多个 agent 通过 wiki 目录与检索共享知识（RAG）
- 对安全通告、到期事项等时效内容获得本地提醒

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Paste a link into chat, say "save this" — Ywiky verifies it, filters ads, summarizes it in your language, and files 
> L95: ### RAG (agents using the wiki as a knowledge channel)
> L101: ## Execution modes — 3 tiers, chosen by access

## 星数曲线

```mermaid
xychart-beta
    title "atukunare/Ywiky 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-19 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a59c646426b6` · [字段定义](../../DATASET.md)*
