# initMAX/zabbix-ai-skills

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/initMAX/zabbix-ai-skills) · [官网](https://www.initmax.com) · 组织维护

**给运维人员的 46 个 AI 技能，通过 MCP 操作 Zabbix 监控**

initMAX（Zabbix 高级合作伙伴）发布的 46 个 Agent Skills 集合：每个技能是一个 SKILL.md 文件，指示 AI 助手按序调用 Zabbix MCP Server 的工具，完成状态查询、事件历史、主机排查、图表、PDF 报告、容量预测、配置审计、维护窗口等监控运维工作。技能遵循开放的 Agent Skills 格式，同一文件可在 Claude Code（插件或复制到技能目录）、Codex、GitHub Copilot、Gemini CLI 中使用；其他 MCP 客户端可粘贴文件内容作为提示词。写操作技能先预览变更并等待确认，只读令牌下停在预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个技能覆盖监控事件、报告、配置变更、模板备份、审计五大类
- 遵循开放 Agent Skills 格式，同一 SKILL.md 兼容 Claude Code/Codex/Copilot/Gemini CLI
- 写操作先预览待变更内容并等待确认，四个批量删除/修改技能仅手动触发
- tools/validate.py 对每次变更校验格式并对照 MCP Server 1.48 工具目录核对工具名

## 适用场景

- 运维值班时用自然语言询问昨晚发生了什么故障并得到可执行的答复
- 批量添加主机、调整触发器、迁移模板等 Zabbix 配置操作
- 生成值班交接、SLA、事后复盘等报告
- 对 Zabbix 配置与安全状况做定期审计与清理

## 场景标签

 · 领域:DevOps/监控运维

## 证据(README 行号)

> L45: **Zabbix AI Skills** are 46 procedures that tell an AI assistant how to do real Zabbix work through the Zabbix MCP 
> L47: Each skill is a `SKILL.md` in the open Agent Skills format, so one file works in Claude Code, Codex, GitHub Copilot

## 星数曲线

```mermaid
xychart-beta
    title "initMAX/zabbix-ai-skills 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-03", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 31 --> 36
    line [33, 32, 33, 34, 35, 35]
```

2026-11-20 33 → 2026-12-19 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `223acf7fcf09` · [字段定义](../../DATASET.md)*
