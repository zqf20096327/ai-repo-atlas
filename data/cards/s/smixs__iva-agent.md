# smixs/iva-agent

⭐ 318 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/smixs/iva-agent) · [官网](https://iva-agent.com) · 个人维护

**自托管的 Telegram 个人 AI 助手，带分层长期记忆**

运行在用户自己服务器上的 Telegram AI 助手：语音、照片、转发消息和决定被整理为 Obsidian 兼容的纯 markdown 卡片库。记忆按日/周/月/年分层折叠，核心文件 CORE.md 随每条提示发送；夜间汇总任务将日记提炼为经 schema 校验的卡片。以 systemd 服务运行，长轮询 Telegram 无需公网 webhook。模型与转写走云端 API（六种可选 provider），需要自备 API key 或订阅，Telegram userbot 功能属可选项且存在违反 Telegram ToS 的风险。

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

- 分层记忆树：逐字日记→周/月/年摘要折叠，CORE.md（≤3600 字符）随每条提示携带
- 语音/音视频笔记用 Deepgram nova-3 转写，自动检测 ru/uz/en
- 个人 CRM、任务提醒、决策卡片与语义搜索（BM25+链接图重排，可选向量模式）
- 提示注入过滤门与密钥脱敏输出门；记忆库为用户自有的私有 git 仓库

## 适用场景

- 在 Telegram 里随手记语音，数月后还能查回与客户的约定
- 把长语音笔记自动变成任务清单和会议卡片
- 用自己的个人账号让助手代读群聊并整理摘要

## 场景标签

`AI 助手` `Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L15: Iva is a self-hosted Telegram AI assistant with layered memory that turns your messages into an Obsidian-compatible
> L57: - **Layered memory** — remembers across months, long after the chat window has scrolled away.
> L160: Six model providers. Pick one and fill its block in `.env`:

## 星数曲线

```mermaid
xychart-beta
    title "smixs/iva-agent 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 261 --> 323
    line [266, 289, 290, 292, 293, 295, 296, 297, 301, 303, 306, 309, 312, 314, 315, 317, 318, 318]
```

2026-11-07 266 → 2026-12-07 318（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5f4185becf60` · [字段定义](../../DATASET.md)*
