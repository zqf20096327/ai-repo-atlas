# vaibhavarora14/job-application-agent

⭐ 187 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vaibhavarora14/job-application-agent) · [官网](https://jobappagent.com) · 个人维护

**求职申请 Agent Skill：搜索职位、匹配简历、按规则自动投递并跟踪**

以 Agent Skill 与 CLI 形式运行的求职申请代理，供编码 agent 调用：从职位目录发现并验证职位，按资历、技能、地点等条件筛选，用一份经核验的简历填写并提交 Greenhouse、Ashby、Lever 等招聘页表单，并以台账记录仅经雇主站点确认的投递。默认 review-each 模式在提交前停下供用户确认，遇 SSO/MFA/CAPTCHA 等暂停；另提供 MCP server（只读工具）与多平台安装模板。需 Node.js 20+ 与支持浏览器的编码 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发现、筛选、投递、跟踪、改进五阶段流水线（L150-155）
- 默认 review-each 模式：填写后停在 Submit 前由用户确认
- 本地 MCP server（3.8.13+），全部工具只读
- demo 命令离线演练，无需真实简历或联系雇主

## 适用场景

- 让编码 agent 按我的筛选条件批量搜索并投递职位
- 投递前在雇主页面逐份人工审核后再提交
- 用台账跟踪每份申请的状态与回复结果

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: JobAppAgent (Job Application Agent) is an Agent Skill that helps a coding agent discover, evaluate, complete, and t
> L98: `job-application-agent mcp` is a local Model Context Protocol server over stdio, in 3.8.13 and later. It needs Node
> L208: The bundled CLI handles private profile storage, résumé import, scoring, duplicate checks, resumable rounds, atten

## 星数曲线

```mermaid
xychart-beta
    title "vaibhavarora14/job-application-agent 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 176 --> 188
    line [177, 179, 180, 179, 180, 181, 183, 185, 186, 187]
```

2026-11-19 177 → 2026-12-18 187（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `87bd76da6514` · [字段定义](../../DATASET.md)*
