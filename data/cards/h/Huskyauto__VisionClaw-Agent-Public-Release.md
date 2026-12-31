# Huskyauto/VisionClaw-Agent-Public-Release

⭐ 26 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Huskyauto/VisionClaw-Agent-Public-Release) · [官网](https://agenticcorporation.net) · 个人维护

**自托管多租户 AI agent 工作区平台，自带密钥接入多家模型**

一个自托管（self-hosted）的多租户 AI agent 工作区平台，README 描述其包含 18 个 persona、430 个工具、68 个技能、108 个声明接入的模型，采用 BYO-keys（用户自带 API 密钥）方式运行。平台覆盖定期任务调度（周报剪辑、周五就绪检查）、支出审批与限额、任务台账、Google Drive 文件集成、Discord/Telegram 通道、模型路由与故障转移、3-lane 前沿模型评审团（jury）等机制。仓库声明仅导出脱敏源码，非完整部署或平台认证。面向自托管运行个人/团队 agent 工作区的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户 agent 工作区，BYO-keys 自带模型密钥
- 3-lane 模型评审团与自动路由、故障转移机制
- 支出审批、限额与检查点等权限控制机制
- 支持 Discord/Telegram 通道与 Google Drive 集成

## 适用场景

- 自托管一套多租户 agent 工作区管理定时内容生产任务
- 按租户隔离地接入多家 LLM 密钥并控制支出
- 通过 Discord/Telegram 与后台 agent 交互

## 场景标签

`模型网关` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: - **Jury, backups and fixes:** owner jury on direct OpenAI, Anthropic and xAI
> L26: - **Claude 5.6 & GPT-6.3 Astra Standing Jury + Sonnet 5.6 Reasoning (GPT-6 Luna Workhorse Preserved):**
> L116:  enforced the 128-tool provider API cap (`capToolsForProviderApi`), bound

## 星数曲线

```mermaid
xychart-beta
    title "Huskyauto/VisionClaw-Agent-Public-Release 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-02 26 → 2026-12-31 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 low · 依据 README sha `ff2258b6e8d0` · [字段定义](../../DATASET.md)*
