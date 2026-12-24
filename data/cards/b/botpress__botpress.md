# botpress/botpress

⭐ 15,035 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/botpress/botpress) · [官网](https://botpress.com) · 组织维护

**客服 AI agent 平台的集成、SDK、CLI 与插件仓库**

Botpress 定位为面向客户支持的 AI agent 平台，本仓库是其开源部分，包含集成、SDK、CLI 与插件。集成覆盖 Zendesk、Freshdesk、Intercom、Salesforce、HubSpot 等客服/CRM 系统，并提供 WhatsApp、Slack、Teams 等渠道接入；插件含人工接管、会话摘要、知识库同步等构建块；开发者工具含 TypeScript SDK、CLI、API Client 及 Zai/Vai/LLMz 三个 AI 库。平台核心（Studio/ADK/Cloud）不在本仓库内，需配合云端使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 4.5 天,年发版 0,75 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:npm 包 `@botpress/cli` 月下载 40,712

## 能力要点

- 8 个客服/CRM 系统的官方集成（Zendesk、Freshdesk、Salesforce 等）
- CLI 可不 fork 仓库直接创建、构建并部署集成
- Zai（LLM 分类/结构化抽取）、Vai（LLM 断言）、LLMz（agent 写并执行 TypeScript）三个 AI 库
- HITL、会话摘要、知识连接器等可复用插件

## 适用场景

- 为客服团队把 AI agent 接入现有 helpdesk/CRM 工作流
- 为自有服务开发并发布集成到 Botpress Hub
- 在 bot 中用 LLM 做文本分类与结构化数据抽取
- 构建带人工接管的多渠道客服机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: This repository is the open-source part of the platform: the integrations, SDK, CLI and plugins that developers use
> L77: The `/packages` folder contains the developer tools used to build, deploy and manage bots, integrations and plugins

## 星数曲线

```mermaid
xychart-beta
    title "botpress/botpress 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15003 --> 15039
    line [15006, 15009, 15012, 15015, 15016, 15013, 15015, 15018, 15017, 15019, 15018, 15020, 15023, 15022, 15020, 15022, 15025, 15027, 15032, 15033, 15036, 15036]
```

2026-11-25 15,006 → 2026-12-24 15,036（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ebf899b960eb` · [字段定义](../../DATASET.md)*
