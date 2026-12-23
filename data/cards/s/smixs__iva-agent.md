# smixs/iva-agent

⭐ 328 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 组织维护

**自托管的 Telegram 个人 AI 助手，把消息沉淀为可检索记忆库**

以 Telegram 机器人为界面、运行在用户自己服务器上的 AI 助手：语音/照片/转发消息被逐字写入 daily markdown 日志，夜间 04:00 汇总为 day→week→month→year 分层卡片，核心文件 CORE.md（≤3600 字符）随每条 prompt 携带，输出 Obsidian 兼容的 vault。提供语音转写（Deepgram nova-3，ru/uz/en 自动检测）、个人 CRM、任务提醒、语义搜索（BM25+链接图重排，可选向量模式）、Google Workspace 操作与 MCP 扩展。所有未信输入经 prompt-injection 消毒门。限制：模型与转写均为用户自选的云端付费 API；userbot 功能违反 Telegram ToS，默认关闭且风险自负。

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

- 分层记忆树：逐字日志 + 夜间汇总卡片 + 随 prompt 携带的 CORE.md
- 六种模型供应商可选，含订阅方式（OpenAI/Claude）与本地兼容端点
- userbot 可从个人账号读群、汇总并代发，服务端强制防封禁护栏
- 注入消毒门与密钥脱敏门；记忆为用户自有的私有 git 仓库

## 适用场景

- 把语音备忘转成任务清单和会议卡片
- 数月后仍能按语义找回与客户的约定内容
- 在聊天里直接起草报价单并写入 Google Docs
- 用个人账号跟进自己顾不过来的群聊摘要

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L53: - **Voice** — voice, audio and video notes transcribed with Deepgram nova-3; auto-detects ru/uz/en.
> L160: Six model providers. Pick one and fill its block in `.env`:

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 304 --> 330
    line [306, 309, 312, 314, 315, 317, 318, 319, 320, 321, 322, 324, 326, 327, 328, 328]
```

2026-11-24 306 → 2026-12-23 328（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c37181a56f6` · [字段定义](../../DATASET.md)*
