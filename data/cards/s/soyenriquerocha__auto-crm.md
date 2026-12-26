# soyenriquerocha/auto-crm

⭐ 86 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/auto-crm) · [官网](https://www.tododeia.com/) · 个人维护 · 中文 README

**给中小企业/销售者的本地 CRM：靠 Claude Code 自动按业务定制**

基于 Next.js + SQLite 的开源 CRM，全部数据保存在本机，无订阅服务。核心机制是用户用 Claude Code 打开项目并执行 /setup，由其询问业务类型、销售管线阶段、线索来源、语言与主题后自动改写配置。功能含看板管线、联系人管理、线索评分、活动跟踪、Webhook 收取表单线索、CSV 导出与邮件摘要。AI 功能分三种模式：Claude Code 终端命令、MCP 连接 Claude Desktop、Web 界面线索分类（需可选 ANTHROPIC_API_KEY）；无 API key 时走规则分类。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /setup 由 Claude Code 自动适配行业、管线、语言与主题
- 8 个 Claude Code 命令：添加线索、管线分析、每日简报等
- 内置 MCP 服务器，可从 Claude Desktop 直接查询与添加联系人
- 所有环境变量可选，无 API key 时以规则模式运行

## 适用场景

- 把分散在各表单的线索自动汇入本地 CRM
- 按自己的行业与销售流程定制管线和字段
- 在 Claude Desktop 里用对话查询热线索或添加联系人
- 离线管理客户数据且不使用外部云服务

## 场景标签

 · 领域:企业应用/客户关系管理

## 证据(README 行号)

> L12: **Un CRM completo que corre 100% en tu maquina. Sin Salesforce. Sin HubSpot. Sin suscripciones.**
> L28: - **IA incluida** — Clasifica leads, analiza tu pipeline, sugiere proximos pasos. Sin necesidad de API key.
> L200: |**Terminal**|No|Comandos en Claude Code (`/add-lead`, `/analyze-pipeline`)|

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/auto-crm 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-26"]
    y-axis "stars" 85 --> 87
    line [86, 86]
```

2026-12-12 86 → 2026-12-26 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fb0aa450d079` · [字段定义](../../DATASET.md)*
