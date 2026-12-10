# gybson63/1c-oData-skill

⭐ 10 · Python · MIT · 推送 2026-07-27 · [GitHub](https://github.com/gybson63/1c-oData-skill) · 个人维护

**通过自然语言与邮件/Telegram 查询 1C 数据的多 Agent 机器人**

基于 1C:Enterprise 标准 OData 接口的 AI 多 Agent 项目：Telegram 与 Email 机器人接收俄语自然语言问题，经元数据分析→OData 查询生成→回复格式化的流水线返回数据库数据。附带供 AI Agent 使用的技能集（MCP 服务器）、配置元数据语义搜索，以及无需 Configurator 即可发布对象到 OData 的外部处理工具。安装依赖 pip 与填入令牌/OData 配置的 env.json。面向 1C 用户与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram/Email 双入口的自然语言查 1C 数据（IMAP/SMTP，HTML 回复含表格图表）
- 多 Agent 流水线：元数据分析员→OData 查询生成→格式化
- skills/ 目录提供 OData、配置结构、元数据搜索等 Agent 技能（含 MCP 服务器）
- EnableODataInterface 外部处理：从企业模式发布对象到 OData

## 适用场景

- 用俄语自然语言直接查询 1C 数据库而无需手写查询
- 通过邮件链与 1C 机器人多轮对话获取数据
- 为 Cursor 等支持 MCP 的 AI 工具接入 1C 元数据检索
- 在企业模式下选择性发布 1C 对象到 OData

## 场景标签

`多智能体` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L5: Работа с 1С:Предприятие через стандартный OData: скиллы для AI-агентов, Telegram- и email-бот с мультиагентной архит
> L20: - Мультиагентный AI-пайплайн: **аналитик метаданных** (опционально) → **OData** (формирование запроса) → **форматте

## 星数曲线

```mermaid
xychart-beta
    title "gybson63/1c-oData-skill 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `abfe11167b77` · [字段定义](../../DATASET.md)*
