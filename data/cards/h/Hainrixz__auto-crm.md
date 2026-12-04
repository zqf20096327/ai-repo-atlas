# Hainrixz/auto-crm

⭐ 86 · TypeScript · MIT · 推送 2026-10-25 · [GitHub](https://github.com/Hainrixz/auto-crm) · [官网](https://www.tododeia.com/) · 个人维护

**本地运行的 CRM：用 Claude Code 把销售流程定制到你的业务**

基于 Next.js + SQLite 的开源 CRM，数据完全留在本机，无外部服务。核心功能包括 KPI 仪表盘、拖拽式 Kanban 销售管道、联系人管理与线索打分、活动时间线、Webhook 收集线索、CSV 导出、邮件摘要等。差异化机制是通过 Claude Code 的 8 个交互命令（/setup、/add-lead 等）按行业、管道阶段、语言与主题自动定制系统，并内置 MCP 服务器可直接由 Claude Desktop 操作。AI 功能分三种模式：终端命令、MCP、网页端分类（后两者无需 API key，网页端可选配 Anthropic key），所有环境变量均为可选。提供 npm 开发/生产脚本与 Docker 部署。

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

- /setup 命令按行业、管道阶段、语言与主题自动定制 CRM
- 内置 MCP 服务器，可从 Claude Desktop 对话操作 CRM 数据
- 线索分类双模式：规则打分（无需 API key）或 Claude API（可选）
- Webhook 接收 Typeform/Tally/Zapier 等表单线索，支持中英/西英字段

## 适用场景

- 把本地客户与商机管理搬到自己电脑上，不依赖订阅服务
- 用对话命令按自己的行业和销售阶段调整 CRM 流程
- 从网页表单自动收集线索并按温度筛选跟进

## 场景标签

 · 领域:企业应用/CRM

## 证据(README 行号)

> L22: Auto-CRM es un CRM open-source que se personaliza automaticamente a tu negocio. Abrelo con Claude Code, ejecuta `/s
> L81: Dos modos: reglas automaticas (sin API key) o IA con Claude (opcional). Score de 0-100 y temperatura automatica.
> L149: |Base de datos|SQLite + Drizzle ORM|

## 星数曲线

```mermaid
xychart-beta
    title "Hainrixz/auto-crm 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-21", "2026-12-03", "2026-12-04"]
    y-axis "stars" 80 --> 87
    line [82, 83, 81, 84, 85, 86, 85, 86, 86]
```

2026-11-01 82 → 2026-12-04 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dece088fbf1b` · [字段定义](../../DATASET.md)*
