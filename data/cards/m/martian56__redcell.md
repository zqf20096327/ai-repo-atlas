# martian56/redcell

⭐ 567 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**面向授权安全测试者的自主 LLM 渗透测试平台**

REDCELL 用一组 LLM agent 在 Kali 容器内端到端执行渗透测试并生成报告：orchestrator 通过 LangGraph plan/act 循环分配目标，executor agent 运行 nmap、nuclei、Metasploit 等结构化工具并记录 findings。模型经 LiteLLM 可插拔，运行按检查点续跑；提供聊天式操作台、agent 浏览器、反向 shell 终端与网络隧道。报告导出 PDF/JSON/SARIF。架构为 FastAPI + React + PostgreSQL + Redis，仅授权测试用途。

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

- LangGraph plan/act 多 agent 引擎，orchestrator 委派 executor 在 Kali 容器内运行真实工具
- 模型经 LiteLLM 可插拔（OpenAI/Anthropic/DeepSeek/Ollama 等）
- 支持反向 shell 捕获、chisel SOCKS 隧道网络 pivoting 与 agent 驱动的 Chromium 浏览器
- 报告导出 PDF/JSON/SARIF，findings 支持人工 triage

## 适用场景

- 对自有或获书面授权的目标系统执行自动化渗透测试
- 对公开 git 仓库或本地目录做源码安全审查
- 在本地启动 DVWA/Juice Shop/WebGoat 作为练习靶场

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 497 --> 573
    line [503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538, 539, 538, 540, 545, 559, 565, 567]
```

2026-12-03 503 → 2027-01-01 567（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `184f8172fca5` · [字段定义](../../DATASET.md)*
