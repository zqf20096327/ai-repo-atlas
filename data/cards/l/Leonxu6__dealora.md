# Leonxu6/dealora

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Leonxu6/dealora) · 个人维护 · 中文 README

**全天候自主开展 B2B 外拓销售的数字员工应用**

以"数字员工"形式运行的自动销售应用：自主寻找潜在客户公司、附证据地调研其需求、用用户自己的邮箱（SMTP/IMAP）写首封邮件并跟进、读到同意后汇报并请用户确认发送日历邀请。内置九项销售技能、每日预算上限、工作时间发送策略与工作台界面，可通过 Telegram/WhatsApp 远程下达决策。运行于用户本地机器，模型由用户自选，需要模型 API key 与一个可用邮箱。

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

- 自主排程的持续销售流程：找客户→调研→写邮件→跟进→约会议
- 调研结论区分证据与推断，未查到的信息如实说明
- 模型可自选：DeepSeek/Qwen/Kimi/GLM/OpenAI 等，兼容 OpenAI API
- 按模型逐次计价的每日预算上限与决策上报机制

## 适用场景

- B2B 外贸/供应商自动寻找并触达潜在买家
- 夜间无人值守时持续处理客户回复并安排跟进
- 通过 Telegram/WhatsApp 远程审批 AI 提出的销售决策

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: ## A digital employee, not an agent you operate
> L32: An agent waits for your prompt, does what it is told and stops. Dora has a job instead: bring you meetings
> L155: - **The model you choose.** DeepSeek, Qwen, Kimi, GLM, MiniMax, OpenAI, Anthropic, Gemini, OpenRouter, or

## 星数曲线

```mermaid
xychart-beta
    title "Leonxu6/dealora 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 5 --> 35
    line [7, 8, 9, 10, 13, 17, 21, 26, 31, 33, 33]
```

2026-12-18 7 → 2027-01-02 33（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0a31f6c0c4d8` · [字段定义](../../DATASET.md)*
