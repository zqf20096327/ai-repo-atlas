# edmozley/freeitsm

⭐ 157 · PHP · MIT · 推送 2026-12-31 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**给 IT 团队的自托管免费 ITSM 平台，内置 AI 功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，含 32 个模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及自助服务门户。AI 功能采用自带密钥（Anthropic/OpenAI/OpenRouter/Azure）或本地模型服务器（Ollama/LM Studio/vLLM/OpenAI 兼容端点），无云端回退；提供 AI 调用日志、Trust Center 审计页与 AI 透明度页面。支持 Docker 部署或 WAMP/XAMPP/LAMP 手动安装，无按席位收费。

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

- 32 个集成模块覆盖工单、资产、CMDB、LMS 等，附自助服务门户
- AI 功能全部自带密钥或本地模型端点，AI 调用有完整审计日志与 SIEM 导出
- 多渠道转工单：邮件、WhatsApp、Telegram、Slack、Teams、Mattermost、网页聊天组件
- Trust Center 从设置实时生成审计所需的 AI 使用事实并可打印 PDF

## 适用场景

- IT 团队自托管工单与资产管理系统
- 内部服务台将邮件、聊天等多渠道请求统一为工单
- 需要 AI 审计记录与透明度说明的组织部署服务台
- 用 CMDB 管理配置项与虚拟化环境资产

## 场景标签

 · 领域:IT 服务管理/企业内部工具

## 证据(README 行号)

> L20: FreeITSM is a complete web-based ITSM platform: **32 integrated modules** covering tickets, assets, knowledge, chan
> L26: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 141 --> 158
    line [142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 157]
```

2026-12-04 142 → 2027-01-02 157（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dfff2f84fe81` · [字段定义](../../DATASET.md)*
