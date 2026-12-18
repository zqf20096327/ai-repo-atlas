# smixs/iva-agent

⭐ 324 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 个人维护

**自托管的 Telegram 个人 AI 助理，分层记忆+个人 CRM**

IVA 是部署在自己服务器上的 Telegram AI 助理：语音/照片/转发消息进入后转为 Obsidian 兼容的纯 markdown 记忆库，含逐日日志、日/周/月/年夜间汇总和 CORE.md 常驻上下文。功能覆盖语音转录（Deepgram nova-3）、视觉描述、个人 CRM、任务提醒、语义搜索、Google Workspace 操作、MCP 与技能扩展、个人账号 userbot。通过一条 install.sh 脚本安装在 Ubuntu/Debian 上，以 systemd 服务运行，模型提供商在 .env 中六选一。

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

- 分层记忆树：逐日 markdown 日志 + 夜间 rollup 生成结构化卡片
- 语音转录支持 ru/uz/en 自动检测（Deepgram nova-3）
- userbot 可用个人账号读群并代回复，带服务端防封措施
- 六个模型提供商可选，含 OpenAI 兼容自定义端点

## 适用场景

- 在 Telegram 里保存并日后检索与客户的约定和决定
- 把语音便签转成任务清单和会议卡片
- 用聊天指令操作 Gmail/日历/文档生成报价单

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L160: Six model providers. Pick one and fill its block in `.env`:
> L171: Default model is deepseek-v4-pro, 131k context. On Go it runs about $14–15/mo all-in ($10 model + $4–5 VPS; the mo

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 295 --> 326
    line [297, 301, 303, 306, 309, 312, 314, 315, 317, 318, 319, 320, 321, 322, 324]
```

2026-11-19 297 → 2026-12-18 324（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0dbc14dd668f` · [字段定义](../../DATASET.md)*
