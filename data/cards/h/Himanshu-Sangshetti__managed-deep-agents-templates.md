# Himanshu-Sangshetti/managed-deep-agents-templates

⭐ 4 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Himanshu-Sangshetti/managed-deep-agents-templates) · [官网](https://ls-agents.pages.dev/) · 个人维护

**LangSmith 托管 Agent 的开源模板目录，可本地运行**

面向 LangSmith Managed Agents 的社区模板目录，收录三个完整项目（Sales Agent、Chief of Staff、Agent Ops），每个模板自带 instructions.md、skills/SKILL.md（称 playbook）与设置说明，可独立本地运行后再接入应用。运行方式为 uv 安装依赖、配置 Anthropic API key、`uv run mda dev` 启动本地服务器并打开 Studio；支持通过 LangSmith Tool Gateway 的 MCP URL 连接工具、设置定时任务、按 LangChain 部署要求部署到 Slack。模型调用会产生费用；项目为独立社区项目，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个完整 Agent 模板：销售、参谋收件箱分诊、Agent 运维监控
- 模板内 instructions.md + skills/SKILL.md 的 playbook 组织方式
- 通过 TOOLS_MCP_URL 连接 LangSmith Tool Gateway 工具
- 支持定时任务与 Slack 渠道部署（uv run mda deploy）

## 适用场景

- 本地试用 LangSmith 托管 Agent 模板并接入自己的数据
- 把会议纪要转成跟进邮件草稿与 CRM 更新建议
- 让 Agent 定期检查收件箱与 LangSmith 运行指标
- 参照模板结构贡献团队常用任务的 Agent 模板

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Community Templates for LangSmith Managed Agents
> L3: An open-source directory of agent templates for LangSmith Managed Agents. Pick a template, try it locally with your 

## 星数曲线

```mermaid
xychart-beta
    title "Himanshu-Sangshetti/managed-deep-agents-templates 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ba77226001df` · [字段定义](../../DATASET.md)*
