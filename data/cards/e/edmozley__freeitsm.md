# edmozley/freeitsm

⭐ 155 · PHP · MIT · 推送 2026-12-26 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**给 IT 团队的免费自托管 ITSM 平台，内置 AI 功能**

FreeITSM 是基于 PHP + MySQL 的自托管 IT 服务管理平台，包含 24 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及面向最终用户的自助门户。AI 功能包括回复清理、知识问答、表单生成、课程编写、RCA 草拟等，采用 bring-your-own-key 方式接入模型服务，也可指向自有模型服务器。系统提供 AI 调用审计日志（含 CSV 导出与 SIEM 可选输出）及 Trust Center 页面，并在网页聊天中标注 AI 回答。MIT 许可，无按席位收费；Docker 部署或 WAMP/XAMPP/LAMP 手动安装。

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

- 24 个集成模块覆盖工单、资产、CMDB、工作流、LMS 等
- AI 功能 bring-your-own-key，支持云端 API 与本地模型服务器两种路径
- AI 调用审计日志（功能、模型、用户、token、结果）与 Trust Center 合规页
- 多渠道转工单：邮件、WhatsApp、Telegram、Slack、Teams、网页聊天组件与自助门户

## 适用场景

- 企业内部 IT 服务台统一管理工单与资产
- 自托管场景下保留数据自主权并启用 AI 辅助功能
- 需要对 AI 调用做审计留痕与合规记录的团队
- 通过网页聊天组件对外提供自助知识问答

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L25: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 138 --> 155
    line [139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154]
```

2026-11-27 139 → 2026-12-26 154（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e4ba2df37b0d` · [字段定义](../../DATASET.md)*
