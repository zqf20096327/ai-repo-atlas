# smixs/iva-agent

⭐ 326 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 组织维护

**自托管的 Telegram 个人 AI 助理，带分层长期记忆**

Iva 是部署在自己服务器上的 Telegram AI 助理：语音、照片、转发的帖子与决定被整理为 Obsidian 兼容的纯 markdown 笔记库，通过日记逐字记录、每日 04:00 归纳汇总（日→周→月→年）与 CORE.md 核心文件构成三层记忆架构。功能覆盖语音转写（Deepgram nova-3，自动检测 ru/uz/en）、个人 CRM、任务提醒、语义搜索（BM25 加链接图重排）、网页搜索、Google Workspace 操作与 MCP 扩展。支持可选 userbot 以本人账号读群并代回（README 明示违反 Telegram ToS 有封号风险）。通过 curl 一条命令安装在 Ubuntu/Debian 上，以 systemd 服务运行；模型与转写走云端 API，数据留存在本地 git 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层记忆树：逐字日志、逐级归纳摘要、CORE.md 常驻提示
- 语音/视频笔记转写并自动检测 ru/uz/en 语言
- 提示注入过滤门与密钥脱敏输出门、用户白名单默认拒绝
- 可选 userbot 带服务端强制防封护栏（FloodWait 合规/随机延迟/熔断）

## 适用场景

- 在 Telegram 里随时记账、存决定，几个月后按语义找回来
- 把语音笔记变成任务清单、邮件草稿和会议卡片
- 在聊天中直接操作 Gmail/Calendar/Drive 等 Google Workspace
- 用本人账号以秘书方式读群、汇总并代为回复

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L53: - **Voice** — voice, audio and video notes transcribed with Deepgram nova-3; auto-detects ru/uz/en.
> L57: - **Layered memory** — remembers across months, long after the chat window has scrolled away.

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 299 --> 326
    line [301, 303, 306, 309, 312, 314, 315, 317, 318, 319, 320, 321, 322, 324, 324]
```

2026-11-20 301 → 2026-12-19 324（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fe6ec3310945` · [字段定义](../../DATASET.md)*
