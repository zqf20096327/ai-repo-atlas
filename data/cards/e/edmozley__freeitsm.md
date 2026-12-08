# edmozley/freeitsm

⭐ 144 · PHP · MIT · 推送 2026-12-06 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，24 个内置模块含 AI 功能**

基于 PHP 8.1–8.4 + MySQL 8.0 的自托管 IT 服务管理平台，含 24 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及最终用户自助门户。AI 功能以自带密钥方式接入（Anthropic、OpenAI、OpenRouter、Azure OpenAI），或对接自有模型服务器（Ollama、LM Studio、vLLM 或任何 OpenAI 兼容端点），无云回退；应用场景包括回复清理、知识问答、表单生成、课程编写、RCA 起草等。支持 Docker 一键部署或 WAMP/XAMPP/LAMP 手动安装，MIT 许可、无按席位收费。后台任务通过每分钟调度 php cron/run.php 执行。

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

- 24 个集成模块覆盖工单、资产、CMDB、知识库、LMS 等
- AI 功能自带密钥接入，支持本地模型服务器且无云回退
- 多渠道入票：邮件、WhatsApp、Telegram、Slack、Teams、网页聊天
- MIT 许可、自托管、无按席位收费

## 适用场景

- 自托管管理 IT 工单与资产
- 用自有模型服务器运行工单与知识库 AI 功能
- 为无企业邮箱的员工开放自助门户

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L22: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 119 --> 146
    line [121, 123, 124, 125, 127, 129, 130, 131, 132, 133, 134, 135, 138, 139, 140, 141, 142, 143, 144, 144]
```

2026-11-08 121 → 2026-12-08 144（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `acdec91d64d7` · [字段定义](../../DATASET.md)*
