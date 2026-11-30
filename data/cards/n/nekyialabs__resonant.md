# nekyialabs/resonant

⭐ 65 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/nekyialabs/resonant) · [官网](https://liveresonant.com) · 组织维护

**自托管的持久化 AI 伴侣应用：身份、记忆与主动联系**

基于 Claude Agent SDK 构建的本地优先、单用户 AI 伴侣应用，运行于 Node.js，数据存储在本地 SQLite 文件中。核心机制包括：通过用户编写的 CLAUDE.md 文件定义 AI 身份并支持热更新；本地运行的 all-MiniLM-L6-v2 模型提供语义搜索，SQLite FTS5 提供全文搜索；编排层支持定时例程、提醒与条件触发的主动消息。仅支持 Anthropic Claude 模型，需用户提供 Claude Code 登录或 Anthropic API key。语音、集成、Command Center 等功能默认关闭，需手动配置密钥开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 存储全部记忆与对话，本地模型提供语义搜索
- CLAUDE.md 纯文本身份文件，编辑后即时生效无需重启
- 编排层支持例程、定时器与条件触发的主动消息
- 可选集成 Google/Discord/Telegram/MCP 工具服务器

## 适用场景

- 自托管一个能记住长期交互历史的 AI 伴侣
- 编写身份文件定制 AI 的名字、语气与关系设定
- 让 AI 在约定时间或条件下主动发起消息

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11:  A local-first, single-user AI partner you host yourself — no matter the model. It remembers, keeps a stable identi
> L15: > **Runtime scope:** Resonant is built specifically for Anthropic's Claude models via the Agent SDK's in-process `q
> L46: - **Semantic search** — find messages *by meaning*, not just exact words, using a local ML model (`all-MiniLM-L6-v2

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-25", "2026-11-30"]
    y-axis "stars" 59 --> 66
    line [60, 61, 60, 62, 63, 64, 65, 65]
```

2026-10-28 60 → 2026-11-30 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b8d99adcc128` · [字段定义](../../DATASET.md)*
