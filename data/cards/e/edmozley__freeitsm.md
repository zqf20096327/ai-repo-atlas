# edmozley/freeitsm

⭐ 156 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台：工单/资产/CMDB 等 32 模块，内置 AI 功能**

基于 PHP 8.1–8.4 与 MySQL 8.0+ 的自托管 IT 服务管理平台，含 32 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及面向最终用户的自助门户。AI 功能以自带密钥方式接入（Anthropic/OpenAI/OpenRouter/Azure OpenAI），也可指向自有模型服务器（Ollama、LM Studio、vLLM 或任何 OpenAI 兼容端点），无云端回退；提供 AI 调用审计日志、Trust Center 与 AI 透明度页面。支持 Docker 与 WAMP/XAMPP/LAMP 手动安装，邮件、WhatsApp、Telegram、Slack、Teams、Mattermost 渠道均可转为工单。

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

- 32 个集成模块覆盖工单、资产、知识、变更、CMDB、工作流与 LMS，另含自助服务门户
- AI 功能支持自带密钥或自有模型服务器（Ollama/vLLM/LM Studio/OpenAI 兼容端点），无云端回退
- 记录每次 AI 提供商调用的审计日志（含 CSV 导出与 SIEM 可选文件）及 Trust Center 报告
- 邮件、WhatsApp、Telegram、Slack、Teams、Mattermost 等渠道统一转为工单

## 适用场景

- 自托管 IT 服务台，管理工单、SLA 与变更流程
- 用 CMDB 管理资产与配置项（含 Hyper-V/Proxmox/vCenter 集成）
- 在自有服务器上部署带 AI 问答与表单生成的知识库
- 让没有公司邮箱的员工通过门户提交与跟踪工单

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L20: FreeITSM is a complete web-based ITSM platform: **32 integrated modules** covering tickets, assets, knowledge, chan
> L26: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 139 --> 157
    line [140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 156]
```

2026-12-01 140 → 2026-12-30 156（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9c9486ed02d2` · [字段定义](../../DATASET.md)*
