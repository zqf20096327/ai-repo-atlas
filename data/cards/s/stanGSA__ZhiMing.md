# stanGSA/ZhiMing

⭐ 282 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/stanGSA/ZhiMing) · [官网](https://zhiming.mom) · 个人维护 · 中文 README

**事实可核验的命理多 Agent 运行时与 MCP Server**

从零手写的 Python LLM Agent Harness（不依赖 LangChain/LangGraph），内置塔罗、六爻、西洋占星、八字、五格姓名、解梦、每日运势七个确定性排盘插件。符号事实（星历、节气、干支、牌面）由确定性代码计算，LLM 仅做叙述合成，其引用的每条事实与 ref_id 逐项经代码校验，不匹配即拒绝重写。支持 single/multi 两种执行模式（编排器并行调度至多 5 个领域专家）、令牌预算与准入控制、危机表达安全边界；同时以 MCP stdio Server 暴露 10 个确定性计算工具供 Claude Desktop 调用。AGPL-3.0 许可，网络服务部署需遵守第 13 条开源义务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性排盘 + 逐项事实绑定校验，幻觉回答被代码拒绝
- multi 模式：编排器并行调度 5 个隔离专家并经审核者交付
- MCP stdio Server 暴露 10 个零 LLM 调用的确定性工具
- 危机表达即时中止并提供地区匹配的求助热线

## 适用场景

- 把命理排盘工具接入 Claude Desktop 做确定性查询
- 作为严格事实校验的 Agent 工程基准做评测实验
- 本地部署塔罗/八字/占星咨询 Web 应用

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: # ZhiMing (知命) — Framework-Free Multi-Agent Harness with Verifiable Facts & MCP Server
> L18: **ZhiMing** is a **framework-free LLM agent harness** written from scratch in Python (no LangChain, no LangGraph), 
> L62: ## Use as an MCP Server (Claude Desktop)
> L160: |`harness/`|Domain-agnostic agent runtime: loop, tool registry, Guard, budget, session, tracer, OpenAI/Anthropic a

## 星数曲线

```mermaid
xychart-beta
    title "stanGSA/ZhiMing 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 72 --> 301
    line [91, 101, 105, 107, 108, 111, 151, 176, 188, 190, 193, 202, 206, 207, 225, 239, 242, 258, 282]
```

2026-12-01 91 → 2026-12-30 282（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3cf356aff360` · [字段定义](../../DATASET.md)*
