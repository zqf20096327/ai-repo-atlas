# NetSendo/NetSendo

⭐ 21 · PHP · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/NetSendo/NetSendo) · [官网](https://netsendo.com) · 组织维护

**自托管邮件/SMS 营销自动化平台，含 CRM、Webinar 与 AI 套件**

基于 Laravel + Vue.js 的自托管邮件与 SMS 营销自动化平台，功能覆盖 MJML 邮件编辑器、直播/自动 Webinar、实时访客统计（WebSocket）、Stripe/Polar/Tpay 数字产品销售、销售漏斗、CRM 联系人管理与自动化工作流。AI 部分：NetSendo Brain、Campaign Auditor、Advisor 与内容生成，使用用户自己的 OpenAI/Anthropic/Gemini/Grok API key；内置 MCP Server，使每个安装可作为一个远程 MCP 服务器供 AI 应用接入。许可为 SILVER 免费计划 + GOLD 订阅的 source-available 模式（NetSendo EULA），Docker Compose 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 邮件/SMS 营销、CRM、Webinar、销售漏斗一体化平台，自托管部署
- AI 套件使用用户自有 API key（OpenAI/Anthropic/Gemini/Grok，GOLD 计划支持 OpenRouter 与本地 Ollama）
- 内置 MCP Server，安装实例可作为远程 MCP 服务器供 Claude/ChatGPT 等接入
- 隐私声明：面板不加载外部主机资源，遥测默认关闭

## 适用场景

- 自托管管理邮件营销活动与订阅者 CRM
- 销售数字产品并搭建自动化跟进漏斗
- 将营销平台作为 MCP 服务器接入 AI 助手
- 托管直播与自动化常青 Webinar

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: NetSendo is a modern email marketing and automation platform that enables:
> L31: - 🤖 **AI Suite** - NetSendo Brain, Campaign Auditor, Advisor and content generation with your own OpenAI, Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "NetSendo/NetSendo 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-27 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `62f3ba8c1fec` · [字段定义](../../DATASET.md)*
