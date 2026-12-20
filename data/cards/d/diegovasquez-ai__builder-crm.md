# diegovasquez-ai/builder-crm

⭐ 48 · TypeScript · MIT · 推送 2026-11-11 · [GitHub](https://github.com/diegovasquez-ai/builder-crm) · 个人维护

**给代理/服务商的 AI 客服 CRM：自动回复线索并推进管道**

自托管的 agentic CRM（自称 ARM），在一个收件箱中聚合 WhatsApp、Instagram、Messenger，AI 代理读取会话历史后通过渠道回复、评定线索、补全客户资料、移动看板阶段并在需要时转人工。核心含角色登录、可配置管道、报告看板、无渠道模拟器与按客户的模块化定制区。MIT 许可，本地模式内置 WebAssembly 版 Postgres 可零账号试用，部署走 Coolify/Docker 或 Vercel；代理响应需配置 OpenRouter key，真实实例需 Supabase 或自建 Postgres+GoTrue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理读历史后回复渠道、更新资料、移动阶段并按会话转人工
- 本地模式内置 Postgres（WASM）+ 演示数据 + 免登录，2 分钟试用
- Claude Code 技能链（adaptar-a-cliente / deploy-coolify）按提示词适配与部署每客户实例
- 客户定制隔离在 config/ 与 modules/，含房地产 nicho 模板

## 适用场景

- 给多个客户各部署一套带 AI 客服的 CRM 实例
- 统一收件箱管理 WhatsApp/Instagram/Messenger 线索
- 用模拟器在不接渠道的情况下调试代理话术

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **ARM** (Agentic Relationship Management) es el CRM operado por agentes de IA. El CRM
> L31: - **Agente de IA** (OpenRouter, modelo por variable): lee el historial, responde por
> L41: - **Simulador**: chatear con el agente sin ningun canal conectado (demos y

## 星数曲线

```mermaid
xychart-beta
    title "diegovasquez-ai/builder-crm 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 26 --> 50
    line [28, 30, 33, 35, 37, 38, 39, 40, 41, 43, 44, 45, 47, 48, 48]
```

2026-11-21 28 → 2026-12-20 48（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2ce6539d2237` · [字段定义](../../DATASET.md)*
