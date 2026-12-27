# Abilityai/trinity

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Abilityai/trinity) · [官网](https://www.ability.ai/trinity) · 组织维护

**给 AI 原生公司自托管的多智能体运行与治理平台**

Trinity 是一个开源自托管的 AI Agent 平台：将编码智能体（Claude Code、OpenAI Codex、Gemini CLI）编排为带部门、角色与汇报关系的团队，提供持久记忆、共享知识沉淀（Cornelius 架构）、git 仓库形态的智能体状态、审计日志、执行台账与人工审批门（Inbox 审批卡）。每个智能体运行在独立容器中，支持按会话切换运行时、成本限制与 kill switch；通过 Slack/Telegram/WhatsApp/语音/MCP/CLI 等通道接入。Apache 2.0 开源，另有企业版模块（SSO、RBAC、合规套件等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个运行时（Claude Code、OpenAI Codex、Gemini CLI）与按会话的模型选择器
- git 仓库形式的智能体状态与 append-only 审计日志（可选 SHA-256 哈希链）
- gated skill 人工审批门、成本限制、循环预算与外呼 kill switch
- 通过 Docker 一行命令安装，支持 DigitalOcean/AWS/Vultr 镜像部署

## 适用场景

- 自托管运行和管理一支带角色与汇报关系的智能体团队
- 对智能体的不可逆操作设置人工审批门与审计留痕
- 让智能体沉淀经验为可复用的指令与笔记（无需重训模型）
- 在自有基础设施上接入 Slack/Telegram 等通道的智能体服务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L26: *Your coding agent writes the agent. Trinity runs it in production - with state, permissions and receipts.* It runs
> L103: A chat per topic, a conversation rail, a live Work card while the agent runs, deliverables you can rate, files by 
> L163: |**Open source - Apache 2.0, free**|**Enterprise adds**|

## 星数曲线

```mermaid
xychart-beta
    title "Abilityai/trinity 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 804 --> 912
    line [813, 816, 817, 822, 825, 827, 828, 829, 834, 839, 848, 850, 851, 854, 860, 869, 872, 876, 879, 881, 883, 887, 891, 894, 897, 900, 903]
```

2026-11-28 813 → 2026-12-27 903（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `db11e9ff42f1` · [字段定义](../../DATASET.md)*
