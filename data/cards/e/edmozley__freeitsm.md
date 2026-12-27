# edmozley/freeitsm

⭐ 156 · PHP · MIT · 推送 2026-12-27 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费 ITSM 平台：24 模块管理工单资产与知识库**

基于 PHP + MySQL 的自托管 IT 服务管理平台，包含工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 等 24 个集成模块，并带终端用户自助服务门户。AI 功能以自带密钥或本地模型服务器方式接入，覆盖回复清理、知识问答、表单生成、课程编写、RCA 起草等；系统记录每次 AI 调用（模型、发起人、token、结果）并支持 CSV 导出与 SIEM 接入，提供 Trust Center 页面向审计者展示 AI 使用事实。多渠道（邮件、WhatsApp、Telegram、Slack 等）可转为工单，支持 Docker 或 WAMP/XAMPP/LAMP 部署。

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

- 24 个集成模块覆盖 ITIL 流程与 CMDB、LMS
- AI 功能 bring-your-own-key 或接本地 Ollama/vLLM 等，无云回退
- AI activity 日志记录每次调用并支持 CSV 导出与 SIEM
- Web chat 标注 AI 回答并提供 How AI is used 透明页

## 适用场景

- 企业内部自托管工单与资产管理
- CMDB 与配置项、虚拟化环境记录管理
- 终端用户自助门户提交与查询工单
- 要求记录与审计 AI 调用的合规场景

## 场景标签

 · 领域:企业 IT 服务管理

## 证据(README 行号)

> L19: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L25: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 138 --> 156
    line [139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155]
```

2026-11-28 139 → 2026-12-27 155（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `322d26ad50c9` · [字段定义](../../DATASET.md)*
