# edmozley/freeitsm

⭐ 145 · PHP · MIT · 推送 2026-12-09 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管免费开源 ITSM 平台，24 个模块含 AI 功能**

基于 PHP + MySQL 的自托管 IT 服务管理平台，通过 Docker 或 WAMP/XAMPP/LAMP 部署，数据保留在用户自己的服务器上。包含 24 个集成模块：工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 及面向最终用户的自助服务门户。工单渠道覆盖邮件、WhatsApp、Telegram、Slack、Teams、Mattermost 和网页聊天组件。AI 功能采用自带密钥（BYOK）模式，支持云 API 或本地模型服务器，无云端回退。MIT 许可，无按席位收费。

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

- 24 个集成模块覆盖工单/资产/CMDB/工作流/LMS 等
- AI 功能 BYOK：支持云 API 或 Ollama/LM Studio/vLLM 等本地端点
- 多渠道入票：邮件、WhatsApp、Telegram、Slack、Teams、网页聊天
- Docker 一键部署，含内置 HTTPS 证书配置

## 适用场景

- 企业内部自托管工单与 IT 资产管理
- 通过网页聊天与自助门户向终端用户提供服务
- 用 CMDB 管理配置项与虚拟化环境
- 搭建内部知识库与 LMS 培训课程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L22: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 19 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 121 --> 147
    line [123, 124, 125, 127, 129, 130, 131, 132, 133, 134, 135, 138, 139, 140, 141, 142, 143, 144, 145]
```

2026-11-11 123 → 2026-12-10 145（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `309e764ea679` · [字段定义](../../DATASET.md)*
