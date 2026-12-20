# aliyevaladddin/AladdinAI

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/aliyevaladddin/AladdinAI) · [官网](https://aladdinai.cc) · 个人维护

**BYOI 自托管 AI Agent 平台：企业自控基础设施可视化构建管理 agent**

开源 BYOI（自带基础设施）AI Agent 平台，面向需要对数据、模型与客户关系拥有控制权的企业。功能覆盖 per-user agent（独立模型/提示词/工具集）、多 agent 协同、向量记忆（MongoDB Atlas）、CRM、订单、多渠道消息（Telegram/WhatsApp/邮件）、语音（Riva ASR）、文档索引、浏览器终端、cron 触发器与评测框架。通过 npx 单命令以 Docker 拉起完整栈，LLM 接入 provider 无关，安全层含 NemoGuard/Llama-Guard 与 GLiNER PII 脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 协同编排与 per-agent 模型/工具/安全栈配置
- MongoDB Atlas 向量检索的私有+共享记忆，gate 决策全程留痕
- CRM、订单、多渠道消息与语音/文档/Office 工具集成
- Golden Set 评测框架与分层 agent 行为限制（gate/工具范围/cron 节流）

## 适用场景

- 在自有 VM/私有基础设施上托管企业 AI agent
- 用平台管理客户联系人、订单与多渠道消息
- 自托管推理（NIM/BentoML）避免依赖共享推理 API

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10:  What is AladdinAI? &nbsp;·&nbsp; open-source BYOI (Bring Your Own Infrastructure) AI Agent Platform.
> L16: AladdinAI is the platform that makes that possible — without building everything from scratch.
> L37: |**Infrastructure**|Manage LLM providers, MongoDB clusters, cloud VMs (SSH), and BentoML deployments from the UI|

## 星数曲线

```mermaid
xychart-beta
    title "aliyevaladddin/AladdinAI 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-15", "2026-12-20"]
    y-axis "stars" 21 --> 24
    line [23, 22, 23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `83c6014ce7b0` · [字段定义](../../DATASET.md)*
