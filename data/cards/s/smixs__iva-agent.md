# smixs/iva-agent

⭐ 320 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 个人维护

**自托管的 Telegram 个人 AI 助手，带分层长期记忆**

以 Telegram 机器人形式运行的个人 AI 助手，自托管在用户自己的服务器上：语音/文字/照片/转发的消息经模型处理后写入 Obsidian 兼容的 markdown 库，通过日/周/月/年夜间汇总与 CORE.md 核心文件实现跨月记忆。功能覆盖语音转录（Deepgram）、照片描述、个人 CRM、任务提醒、Google Workspace 操作、MCP 扩展与 userbot 代读群聊。安装需 Ubuntu/Debian 环境与 bot token，模型与转录走用户自选的云端 API。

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

- 分层记忆树：每日逐字日志+夜间汇总+≤3600 字符的 CORE.md 进入每条提示
- 六种模型提供方可选，含 Ollama Cloud、OpenRouter 与自定义 OpenAI 兼容端点
- userbot 可从用户本人账号读群聊、代回复，带服务端防封禁护栏
- prompt 注入清洗门与密钥脱敏输出门

## 适用场景

- 在 Telegram 里用语音备忘录生成任务清单和邮件草稿
- 数月后检索与客户达成的约定和决策记录
- 让助手代读群聊并汇总需要我处理的消息
- 通过对话操作 Gmail/Calendar/Drive 等 Google Workspace

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L37: The rest — for business owners, specialists, executives and everyday life: **Use cases**.

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13"]
    y-axis "stars" 290 --> 322
    line [292, 293, 295, 296, 297, 301, 303, 306, 309, 312, 314, 315, 317, 318, 319, 320]
```

2026-11-14 292 → 2026-12-13 320（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `bc3e37ee743a` · [字段定义](../../DATASET.md)*
