# edmozley/freeitsm

⭐ 157 · PHP · MIT · 推送 2026-12-31 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，内置 BYOK 的 AI 功能**

基于 PHP + MySQL 的 32 模块 ITSM 平台，覆盖工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及自助服务门户，通过 Docker 或 WAMP/XAMPP/LAMP 部署，数据留在自有服务器。AI 功能采取自带密钥模式（Anthropic、OpenAI、OpenRouter、Azure OpenAI）或本地模型服务器（Ollama、LM Studio、vLLM、任何 OpenAI 兼容端点），无云端回退；提供 AI 活动审计日志（含 CSV 导出与 SIEM 可选文件）、Trust Center 审计信息页面与 AI 使用透明度提示。许可证为 MIT，无按席位收费。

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

- 32 个集成模块：工单、资产、CMDB、知识库、工作流、LMS 等
- AI 功能自带密钥或本地模型端点（Ollama/LM Studio/vLLM），无云端回退
- AI 活动审计日志：每次调用的模型、用户、token 与结果，CSV 导出及可选 SIEM 输出
- MIT 许可、无按席位费用，Docker 一键部署

## 适用场景

- 企业内部自托管 IT 服务台与工单管理
- 用自有 LLM 密钥为工单回复、知识问答、RCA 起草提供 AI 辅助
- 需要满足审计要求的 AI 使用记录与透明度披露
- 无公司邮箱的员工也能使用的自助服务门户

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: FreeITSM is a complete web-based ITSM platform: **32 integrated modules** covering tickets, assets, knowledge, chan
> L26: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 140 --> 158
    line [141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157]
```

2026-12-03 141 → 2027-01-01 157（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69ee09a3b918` · [字段定义](../../DATASET.md)*
