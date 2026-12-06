# legostin/piomio

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/legostin/piomio) · [官网](https://piomio.io) · 个人维护 · 中文 README

**自托管的多智能体团队，代你处理邮件与日常事务**

一个自托管的开源个人智能体平台：运行在用户自己的电脑或服务器上，提供一组带名字、记忆与分工的 agent，通过官方 Claude Code、Codex、Kimi Code CLI 调用已有订阅的模型额度。核心机制包括任务分派与多 agent 协作、浏览器 Teach mode 将操作保存为可复用技能、所有外发动作（邮件/支付/推送）需用户审批、密钥存于模型不可见的 vault、带哈希链审计日志。提供 macOS/Windows 安装包、Linux 服务器脚本安装与 iPhone beta 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 Claude Code/Codex/Kimi Code CLI 使用已有订阅，额度用尽自动切换
- Teach mode：浏览器操作演示一次即保存为技能
- 外发动作（邮件/支付/推送）逐项审批，密钥存于模型不可见的 vault
- 哈希链审计日志记录所有工具调用与 vault 访问

## 适用场景

- 让 agent 整理邮箱、起草回复并归类订阅邮件
- 演示一次网页下单操作，让 agent 定期自动执行
- 在 Mac/服务器上自托管，通过 Telegram/浏览器/iPhone 随时与 agent 对话
- 定时生成新闻摘要频道与晨报简报

## 场景标签

`多智能体` `浏览器自动化` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A small team of AI agents that lives on your own computers.
> L28: Piomio is a personal agent platform you run yourself. You get a small team of agents, each with a name, a face, a j
> L106: - **Brains** are what agents think with: the official Claude Code, Codex and Kimi Code CLIs, signed in with your o

## 星数曲线

```mermaid
xychart-beta
    title "legostin/piomio 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `339923527b5c` · [字段定义](../../DATASET.md)*
