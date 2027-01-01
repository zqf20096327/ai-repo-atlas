# vaibhavarora14/job-application-agent

⭐ 194 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vaibhavarora14/job-application-agent) · [官网](https://jobappagent.com) · 个人维护

**AI 求职申请 agent：搜索职位并按你的规则代投与追踪**

以 Agent Skill + CLI 形式分发的求职自动化工具，交由用户的编码 agent 执行职位发现、资格筛选、表单填写与提交追踪。核心机制：仅使用一份经过验证的简历、禁止不可核实声明、提交前默认 review-each 模式停在校验、只记录雇主站点确认后的申请。覆盖 Greenhouse/Ashby/Lever 等通道，支持 npm 安装、MCP server 接入、多平台模板与可选 Free.ai 文本辅助。遇到 SSO/MFA/CAPTCHA 等场景暂停。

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

- 五阶段流程：Discover/Qualify/Apply/Track/Improve，基于版本化职位目录与社区注册表
- 两档自主级别：默认 review-each 停于提交前，可选 opt-in 的 routine-auto
- 本地 MCP server（stdio）提供 status/community_jobs 等只读工具
- 可配置 Cloudflare D1/R2 云状态后端实现多主机共享与单主机提交租约

## 适用场景

- 让编码 agent 帮我批量搜索并投递工程岗位
- 投递前逐份在雇主页面人工确认表单内容
- 用 ledger 命令追踪每份申请的回复与面试进展
- 多台可信设备间共享简历与申请状态

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: JobAppAgent (Job Application Agent) is an Agent Skill that helps a coding agent discover, evaluate, complete, and t
> L3: ### Search roles, match them to one verified résumé, apply within your rules on Greenhouse, Ashby and Lever, and tra
> L208: The bundled CLI handles private profile storage, résumé import, scoring, duplicate checks, resumable rounds, atten

## 星数曲线

```mermaid
xychart-beta
    title "vaibhavarora14/job-application-agent 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 178 --> 195
    line [179, 180, 181, 183, 185, 186, 187, 189, 191, 192, 193, 194, 194]
```

2026-12-02 179 → 2027-01-01 194（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `53695ee3ae2e` · [字段定义](../../DATASET.md)*
