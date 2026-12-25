# edmozley/freeitsm

⭐ 153 · PHP · MIT · 推送 2026-12-24 · [GitHub](https://github.com/edmozley/freeitsm) · [官网](https://freeitsm.co.uk) · 个人维护

**自托管的开源 ITSM 平台：工单、资产、CMDB 等 24 个模块，AI 功能内置**

基于 PHP 8.1–8.4 + MySQL 8.0 的自托管 IT 服务管理平台，含工单、资产、知识库、变更、问题、任务、CMDB、工作流、LMS 等 24 个集成模块及面向最终用户的自助服务门户。AI 功能（回复清理、知识问答、表单生成、课程编写、RCA 起草等）采用自带密钥模式，支持 Anthropic/OpenAI/OpenRouter/Azure OpenAI 或本地模型服务器（Ollama/LM Studio/vLLM 等 OpenAI 兼容端点），并提供 AI 调用审计日志、Trust Center 与 AI 透明度页面。MIT 许可，无按席位收费。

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

- 24 个集成模块覆盖工单/资产/CMDB/知识库/工作流/LMS
- AI 功能自带密钥或本地模型服务器，无云回退
- 系统内置 AI 调用审计日志（模型、使用者、token、结果）与 Trust Center
- Docker 一键部署，数据留在自有服务器

## 适用场景

- 自托管搭建 IT 服务台与工单流程
- IT 资产与配置项（CMDB）统一管理
- 面向内部员工的 IT 知识库与自助门户
- 构建面向运维知识库的 AI 问答与培训（LMS）

## 场景标签

 · 领域:IT 服务管理/企业管理软件

## 证据(README 行号)

> L19: FreeITSM is a complete web-based ITSM platform: **24 integrated modules** covering tickets, assets, knowledge, chan
> L25: - 🤖 **AI included, not upsold** — reply cleanup, knowledge Q&A, form generation, course authoring, RCA drafting and
> L48: docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "edmozley/freeitsm 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 137 --> 154
    line [138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153]
```

2026-11-26 138 → 2026-12-25 153（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b021804d5d80` · [字段定义](../../DATASET.md)*
