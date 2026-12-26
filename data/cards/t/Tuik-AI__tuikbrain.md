# Tuik-AI/tuikbrain

⭐ 5 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Tuik-AI/tuikbrain) · [官网](https://tuik.ai) · 组织维护

**自托管多模态第二大脑 MCP 服务器：统一管理笔记/邮件/日程/跟进**

自托管的个人知识管理 MCP 服务器，笔记以纯 Markdown 文件存储并配合 Postgres/pgvector 做语义检索。通过 MCP 接入 Claude、ChatGPT、Cursor、Hermes Agent、Telegram 和 CLI，用 OpenRouter 单一 key 覆盖聊天、搜索、语音转录、图片读取与重排，Composio 处理 10 个应用（Gmail/Notion/Slack 等）的一键登录与同步。提供 8 个后台定时任务（会前简报、晨报、跟进提醒等），支持语音转结构化笔记、截图搜索、撤销与版本历史。与 GBrain 定位相同的替代方案，宣称简化配置为 2-3 个 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown + Postgres/pgvector 存储，纯文本文件可被 Obsidian 直接打开
- 单一 OpenRouter key 覆盖聊天/搜索/转录/图片读取/重排，2-3 个 key 即可运行
- 10 个应用 1-click 登录（Composio），支持同应用多账户，写操作需审批确认
- 8 个后台任务：会前简报、晨报、跟进提醒、每周回顾等定时自动运行

## 适用场景

- 把笔记、邮件、会议、照片集中到一个自托管的私人知识库
- 通过 Claude/ChatGPT/Cursor/Telegram 对话式保存、检索和整理笔记
- 会前自动收到简报、逾期承诺自动提醒
- 语音备忘与截图存档后可按内容检索

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L18: So we built **Tuik Brain** at tuik.ai to keep what works without the setup tax. Your notes live as plain Markdown f
> L49: - **2 to 3 keys instead of ten:** OpenRouter handles chat, search, image reading, voice transcription, and rerankin
> L84: Connect **Gmail, Google Calendar, Outlook (Microsoft 365), Google Drive, Notion, Slack, HubSpot, ClickUp, Granola, 

## 星数曲线

```mermaid
xychart-beta
    title "Tuik-AI/tuikbrain 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-19 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1426869a9d95` · [字段定义](../../DATASET.md)*
