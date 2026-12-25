# martian56/redcell

⭐ 539 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**AI agent 平台：自主跑完渗透测试并生成报告**

REDCELL 以 LLM agent 团队执行渗透测试：orchestrator 制定计划并分派目标给 executor agent，后者在 Kali 容器内通过 docker exec 运行 nmap、nuclei、Metasploit 等真实工具并记录发现。操作者通过聊天控制台观看并干预全过程，包括 agent 浏览器、reverse shell 终端与活动流。模型经 LiteLLM 可插拔，每次运行有检查点可续跑，报告支持 PDF/JSON/SARIF 导出。仅限授权测试用途，部署依赖 Docker。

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

- LangGraph plan/act 循环驱动多 agent 渗透测试执行
- 经 LiteLLM 可接入 OpenAI、Anthropic、DeepSeek、本地 Ollama 等
- 工具级限制闸门：read-only/no exploitation 在工具层强制执行
- 导出 PDF、JSON、SARIF 报告

## 适用场景

- 对自己拥有或有书面授权的系统做自动化渗透测试
- 对公开或本地代码库做源码安全审查
- 用 DVWA/Juice Shop 等本地靶场练习

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3:  AI agents that run a penetration test end to end and write the report.
> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 406 --> 551
    line [418, 419, 422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538, 539, 539]
```

2026-11-26 418 → 2026-12-25 539（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `27c0668c3a39` · [字段定义](../../DATASET.md)*
