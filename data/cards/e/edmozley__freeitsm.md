# edmozley/freeitsm

⭐ 156 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费 ITSM 平台：工单/资产/知识库等 32 模块，AI 功能自带**

基于 PHP + MySQL 的自托管 IT 服务管理平台，包含工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 等 32 个模块及最终用户自助门户。AI 功能以自带密钥（Anthropic/OpenAI/OpenRouter/Azure OpenAI）或本地模型端点（Ollama/LM Studio/vLLM 等兼容端点）方式接入，涵盖回复清理、知识问答、表单生成、课程编写、RCA 草拟；内置 AI 调用日志、Trust Center 与 AI 透明度页面。支持 Docker 或 WAMP/XAMPP/LAMP 手动安装。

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

- 32 个集成模块：工单、资产、CMDB、工作流、LMS 等，含自助门户
- AI 功能自带：按 BYOK 或本地模型端点接入，记录每次 AI 调用并可导出 CSV/SIEM
- 多渠道转工单：Email、WhatsApp、Telegram、Slack、Teams、Mattermost、可嵌入网页聊天
- MIT 许可、无按席位收费、数据保留在自有服务器

## 适用场景

- IT 团队自托管管理工单、资产与变更流程
- 为最终用户提供自助门户与多渠道报障入口
- 在自有模型服务器上运行 AI 辅助功能并审计每次调用

## 场景标签

`知识库管理` · 领域:知识与检索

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9d4f49be82ca` · [字段定义](../../DATASET.md)*
