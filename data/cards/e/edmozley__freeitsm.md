# edmozley/freeitsm

⭐ 151 · PHP · MIT · 推送 2026-12-22 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，含工单、资产、CMDB 与内置 AI 功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，含 24 个模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS、自助服务门户等。AI 功能包括回复清理、知识问答、表单生成、课程编写、RCA 草拟，均为自带密钥或本地模型服务器（无云回退）。提供 AI 活动审计日志（CSV 导出、SIEM 对接）与面向审计的 Trust Center。通过 Docker compose 或 WAMP/XAMPP/LAMP 手动安装，后台任务由单一定时任务驱动。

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

- 24 个集成模块覆盖工单、资产、CMDB、知识库、工作流、LMS 等
- AI 功能自带密钥（Anthropic/OpenAI/OpenRouter/Azure）或接本地模型服务器，无云回退
- AI 活动审计：记录每次调用的模型、tokens 与结果，支持 CSV 导出与 SIEM
- 全渠道转工单：邮件、WhatsApp、Telegram、Slack、Teams、网页聊天组件

## 适用场景

- 中小企业自托管 IT 服务台，管理工单与 SLA
- IT 资产与配置项（CMDB）登记管理
- 搭建面向最终员工的自助服务门户与知识库问答
- 需要 AI 调用审计记录以满足合规审查的 IT 团队

## 场景标签

`工作流自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L19: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L25: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 133 --> 152
    line [134, 135, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151]
```

2026-11-24 134 → 2026-12-23 151（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `23d73ec06a59` · [字段定义](../../DATASET.md)*
