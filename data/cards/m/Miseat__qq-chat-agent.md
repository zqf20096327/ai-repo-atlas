# Miseat/qq-chat-agent

⭐ 3 · JavaScript · 推送 2026-12-26 · [GitHub](https://github.com/Miseat/qq-chat-agent) · [官网](https://www.npmjs.com/package/koishi-plugin-qq-chat-agent) · 个人维护 · 中文 README

**给 QQ 群聊机器人一键集成 AI 陪聊、记忆、群管与 WebUI**

面向 Koishi 框架的 QQ 群聊/私聊 AI Agent 元包，一次安装自动纳入 7 个 @nestim 子插件：核心对话（含自主沉默）、SQLite 长期记忆、联网搜索与网页读取、语义群管与踢人审批、AI 调用监控、聊天风格、表情包选图、私聊主动消息，并附带独立 WebUI 管理台。依赖任一 OneBot 协议端（NapCat/LLOneBot 等）；LLM 侧走 openai-compatible 接口或 Gemini 原生接口，需自备 API Key。Node 18/20 下自动降级跳过 sqlite/webui/monitor。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 元包一键纳入 7 个子插件，含总开关按需启停
- 长期记忆写入/检索/归纳与表情包语义选图
- AI 调用监控：Token、成本估算、KV Cache 命中率、P50/P95/P99 延迟
- WebUI 管理台支持 token 密令鉴权、配置热重载与监控 CSV 导出

## 适用场景

- 让 QQ 群机器人像群友一样陪聊、记梗、发图
- 按群规自动审核、禁言、撤回并发起踢人审批
- 用 WebUI 查看调用量、费用与延迟统计
- 私聊场景下配置白名单内的 AI 自动回复与定时私发

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一站式轻量 **QQ 群聊 / 私聊 AI Agent 全家桶**（Koishi 元包）。
> L50: |`aiProvider`|`openai-compatible`|可选 `openai-compatible`（DeepSeek / OpenAI / 火山引擎 / OneAPI 等）或 `gemini` 原生接口|

## 星数曲线

```mermaid
xychart-beta
    title "Miseat/qq-chat-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3fc74790877d` · [字段定义](../../DATASET.md)*
