# vaibhavarora14/job-application-agent

⭐ 186 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vaibhavarora14/job-application-agent) · [官网](https://jobappagent.com) · 个人维护

**面向求职者的 AI 投递 Agent：按规则搜索、匹配简历并跟踪投递**

JobAppAgent 以 Agent Skill + CLI 形式提供，交由编码代理执行求职投递流程：从带版本的招聘源目录发现职位并到雇主官网验证，按资历/技能/地点/授权等条件筛选，用单一已验证简历填表投递，仅记录雇主站点确认成功的提交并去重。默认 review-each 模式在雇主页面填完并停在 Submit 前供人工确认，可按需开启 auto-apply；遇 SSO/MFA/CAPTCHA、法律声明、无法验证的声明即暂停。提供 MCP server（5 个只读工具）、多平台设置模板，支持 Cloudflare D1 跨主机状态后端。需 Node.js 20+ 与支持浏览器的编码代理。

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

- 四阶段流程：Discover/Qualify/Apply/Track，仅记录已确认的提交
- 默认 review-each 人工审核模式，auto-apply 需 opt-in 授权且可随时撤销
- 本地 MCP server（stdio）提供 5 个只读工具，不打开浏览器或提交申请
- 简历与档案存于 OS 凭据库（macOS Keychain/Windows Credential Manager/Linux Secret Service），不读取 cookie/会话文件

## 适用场景

- 让编码代理按我的筛选规则批量发现并投递职位
- 在 Submit 前人工审核每份自动填写的申请表
- 用 ledger 命令跟踪申请状态并记录回复/面试/录用结果

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: JobAppAgent (Job Application Agent) is an Agent Skill that helps a coding agent discover, evaluate, complete, and t
> L90: `job-application-agent mcp` is a local Model Context Protocol server over stdio, in 3.8.13 and later. It needs Node
> L200: The bundled CLI handles private profile storage, résumé import, scoring, duplicate checks, resumable rounds, atten

## 星数曲线

```mermaid
xychart-beta
    title "vaibhavarora14/job-application-agent 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 174 --> 187
    line [175, 177, 179, 180, 179, 180, 181, 183, 185, 186, 186]
```

2026-11-18 175 → 2026-12-17 186（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `cb056562452a` · [字段定义](../../DATASET.md)*
