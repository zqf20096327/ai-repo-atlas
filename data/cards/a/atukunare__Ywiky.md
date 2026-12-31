# atukunare/Ywiky

⭐ 20 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/atukunare/Ywiky) · 个人维护

**把聊天中粘贴的链接/文本沉淀为可搜索的 AI 知识库 wiki**

以 Agent Skill 形式提供的知识管理工具：用户在聊天中粘贴链接并说 save this，流程为验证链接（HTTP 状态、重定向）、区分广告与有效内容、翻译并摘要到目标语言、写入本地 Markdown wiki，并对时效性内容生成本地提醒队列。零第三方依赖，仅需 curl 与 Python 标准库，支持 Claude Code/Hermes/Codex CLI/Cursor 三种接入层级（纯提示词、URL 读取、完整本地脚本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 链接到达即验证（HTTP 状态、重定向）并过滤广告内容
- 内容翻译+摘要后以精炼笔记存入本地 Markdown wiki
- 本地优先的提醒队列，可选接入 Slack/Discord/Telegram/ntfy
- 三档执行模式适配无 shell/无文件访问的 agent

## 适用场景

- 把聊天中看到的好文章一键保存为可检索笔记
- 让多个 AI agent 通过 RAG 共用同一个知识库
- 对安全公告、截止日期等时效内容自动提醒

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Paste a link into chat, say "save this" — Ywiky verifies it, filters ads, summarizes it in your language, and files 
> L31: |🔎|**Verify**|Links are checked on arrival (HTTP status, redirects). Ads are separated from genuinely useful conten
> L109: ### RAG (agents using the wiki as a knowledge channel)

## 星数曲线

```mermaid
xychart-beta
    title "atukunare/Ywiky 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-31"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-19 20 → 2026-12-31 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `c2757dfa3437` · [字段定义](../../DATASET.md)*
