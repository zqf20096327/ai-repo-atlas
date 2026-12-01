# siddsachar/row-bot

⭐ 1,702 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/siddsachar/row-bot) · [官网](https://row-bot.ai) · 个人维护

**本地优先的桌面 AI 助手：记忆、工作流与代理执行**

面向个人用户的本地优先桌面 AI 助手：以对话方式委托任务，将记忆存于本地知识图谱，可在文件、代码、设计与浏览器中工作，支持目标、委托代理、工作流（定时/webhook/链式）、审批机制与活动日志。模型接入支持 ChatGPT/Claude/Grok 订阅、API key、OpenRouter 免费模型或本机模型（Ollama/LM Studio/vLLM/llama.cpp）。数据保存在本机；单所有者多设备架构，非多用户托管。Windows/macOS 提供安装包，Linux 提供脚本安装，亦可 Docker 或 Railway 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地知识图谱记忆，可导入 ChatGPT/Claude/Gemini 的记忆数据
- 风险操作需 Approve/Deny 审批，活动日志记录每个动作
- 语音对话支持本机 Whisper/Kokoro 或云端实时语音
- 连接 Telegram/WhatsApp/Discord/Slack/SMS 渠道

## 适用场景

- 让助手在本机文件与代码中完成报告、应用等实际任务
- 用本地模型管理个人数据与记忆，不上传云端
- 定时工作流与失败提醒的自动化执行
- 通过手机或消息渠道远程接收通知与审批请求

## 场景标签

`AI 助手` `语音 Agent` `知识图谱` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Row-Bot is a local-first desktop AI assistant for doing real work with models,
> L27: - **Conversations that do the work** - ask for a deck, an app or a report and

## 星数曲线

```mermaid
xychart-beta
    title "siddsachar/row-bot 星数(近 24 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1640 --> 1707
    line [1673, 1675, 1678, 1681, 1683, 1645, 1685, 1686, 1687, 1688, 1690, 1691, 1693, 1694, 1695, 1694, 1696, 1695, 1696, 1697, 1698, 1699, 1702, 1702]
```

2026-10-29 1,673 → 2026-12-01 1,702（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `1daddc6e2ec5` · [字段定义](../../DATASET.md)*
