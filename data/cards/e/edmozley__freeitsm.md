# edmozley/freeitsm

⭐ 151 · PHP · MIT · 推送 2026-12-22 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**给 IT 团队的自托管免费 ITSM 平台，含 24 个模块**

基于 PHP + MySQL 的自托管 IT 服务管理平台，集成工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 等 24 个模块，并提供面向最终用户的自助门户。AI 功能包括回复清理、知识问答、表单生成、课程编写、RCA 草拟等，采用自带密钥模式接入云服务商，也可指向自有模型服务器，且提供 AI 调用审计日志（记录调用方、模型、token 与结果，支持 CSV 导出）。提供 Docker 与 WAMP/XAMPP/LAMP 手动安装两种方式。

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

- 24 个集成模块覆盖工单、资产、CMDB、工作流与 LMS
- 自带密钥接入 Anthropic/OpenAI/OpenRouter/Azure OpenAI，或对接 Ollama/LM Studio/vLLM 等本地端点
- AI 活动审计：记录每次调用的功能、模型、用户、token 与结果，可导出 CSV
- 邮件、WhatsApp、Telegram、Slack、Teams 等多渠道转工单

## 适用场景

- 自托管搭建 IT 服务台与工单系统
- 用 CMDB 与资产管理模块盘点配置项
- 通过自助门户让无企业邮箱的员工也能提单
- 对接自有模型服务器实现数据不出内网的 AI 功能

## 场景标签

`工作流自动化` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `467dea3df5ec` · [字段定义](../../DATASET.md)*
