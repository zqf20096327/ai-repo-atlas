# edmozley/freeitsm

⭐ 149 · PHP · MIT · 推送 2026-12-14 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**免费自托管 ITSM 平台，内置 AI 功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，含 24 个模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及自助服务门户，MIT 许可、无按席位收费。AI 功能包括回复清理、知识问答、表单生成、课程编写、RCA 草拟，采用自带密钥（Anthropic/OpenAI/OpenRouter/Azure OpenAI）或本地模型服务器（Ollama/LM Studio/vLLM 等 OpenAI 兼容端点），无云回退。工单渠道覆盖邮件、WhatsApp、Telegram、Slack、Teams、Mattermost 与可嵌入网页聊天。提供 Docker 镜像与 WAMP/XAMPP/LAMP 手动安装，定时任务运行 php cron/run.php。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个集成模块：工单、资产、CMDB、工作流、LMS 等
- AI 功能自带密钥或本地模型端点（Ollama/vLLM/OpenAI 兼容）
- 每个渠道都可转为工单：邮件、WhatsApp、Telegram、Slack 等
- Docker Compose 一键部署，数据留在自有服务器

## 适用场景

- 自托管管理 IT 工单、资产与 CMDB
- 用本地模型服务器处理工单回复清理与知识问答
- 将邮件、Slack、Telegram 等渠道消息统一转为工单

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L16: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L22: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 129 --> 149
    line [130, 131, 132, 133, 134, 135, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 148]
```

2026-11-18 130 → 2026-12-17 148（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `174889d2903c` · [字段定义](../../DATASET.md)*
