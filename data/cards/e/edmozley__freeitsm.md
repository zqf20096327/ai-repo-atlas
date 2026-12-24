# edmozley/freeitsm

⭐ 153 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台：24 个模块含 AI 功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，包含 24 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS、自助服务门户等。AI 功能按自带密钥方式接入云服务商，或连接本地模型服务器，无云端回退；提供 AI 调用审计记录（含 CSV 导出）与 Trust Center 审计信息页。多渠道（邮件、WhatsApp、Telegram、Slack 等）可转工单。提供 Docker 部署与 WAMP/XAMPP/LAMP 手动安装路径。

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

- 24 个集成 ITSM 模块与自助服务门户
- AI 功能全部 bring-your-own-key，支持 Anthropic/OpenAI/OpenRouter/Azure 或本地模型端点
- AI 调用全量记录与 Trust Center 审计页面，可导出 PDF
- 邮件、WhatsApp、Telegram、Slack、Teams、Mattermost、网页聊天等多渠道转工单

## 适用场景

- 企业内部搭建免费的 IT 服务台与工单系统
- 管理 IT 资产与 CMDB 配置项
- 搭建面向终端用户的知识库与自助服务门户

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L19: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L25: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 134 --> 153
    line [135, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152]
```

2026-11-25 135 → 2026-12-24 152（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5d728952be5f` · [字段定义](../../DATASET.md)*
