# martian56/redcell

⭐ 538 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**AI 红队平台：自主 LLM 代理在 Kali 容器内完成渗透测试并生成报告**

REDCELL 由编排器规划任务并分派给执行器代理，代理在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具，记录 findings、loot 与主机，最后生成 PDF/JSON/SARIF 报告。提供操作台：驱动编排器的聊天、实时活动流、代理浏览器直播视图与反向 shell 终端。模型经 LiteLLM 可插拔，运行逐步 checkpoint 可断点续跑，支持 read-only/no exploitation 等工具级硬约束，内置 10 个可编辑技术 playbook 及本地漏洞靶场。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph plan/act 多代理引擎，编排器分派目标给执行器代理
- 结构化工具解析输出至攻击面/findings，Metasploit 会话可移交监听器
- 模型经 LiteLLM 可插拔，支持 OpenAI/Anthropic/Google/Ollama 等
- 报告导出 PDF/JSON/SARIF，附管理摘要与方法论

## 适用场景

- 对自有或已授权的系统执行端到端自动化渗透测试
- 本地起 DVWA/Juice Shop/WebGoat 靶场练习红队流程
- 对公开或本地代码仓库做源码安全审查

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 403 --> 550
    line [415, 417, 418, 419, 422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538]
```

2026-11-24 415 → 2026-12-23 538（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9ba348f8be62` · [字段定义](../../DATASET.md)*
