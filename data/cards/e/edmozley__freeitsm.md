# edmozley/freeitsm

⭐ 140 · PHP · MIT · 推送 2026-11-29 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，含 AI 辅助功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，包含 24 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 等，并带有面向最终用户的自助服务门户。支持 Docker 或 WAMP/XAMPP/LAMP 手动部署。AI 功能采用自带密钥模式（Anthropic、OpenAI、OpenRouter、Azure OpenAI），或连接本地模型服务（Ollama、LM Studio、vLLM 或任何 OpenAI 兼容端点），无云端回退；AI 用于回复清理、知识问答、表单生成、课程编写、RCA 草拟等场景。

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

- 24 个集成模块覆盖工单、资产、知识库、CMDB、工作流、LMS 等
- AI 功能自带密钥或接本地模型服务器（Ollama/LM Studio/vLLM/OpenAI 兼容端点）
- 多渠道转工单：邮件、WhatsApp、Telegram、Slack、Teams、Mattermost、网页聊天组件
- Docker 一键部署或 WAMP/XAMPP/LAMP 手动安装，数据留在自有服务器

## 适用场景

- 为 IT 团队自托管工单与资产管理而无需按席位付费
- 用统一门户接收邮件、聊天与社交媒体渠道的用户请求
- 在内网用本地模型服务运行知识问答与回复清理等 AI 功能
- 用 CMDB 与虚拟化数据管理配置项与资产

## 场景标签

`工作流自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L16: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L22: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 110 --> 142
    line [115, 117, 118, 119, 112, 121, 123, 124, 125, 127, 129, 130, 131, 132, 133, 134, 135, 138, 139, 140, 140]
```

2026-10-28 115 → 2026-11-30 140（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1bc2c5053479` · [字段定义](../../DATASET.md)*
