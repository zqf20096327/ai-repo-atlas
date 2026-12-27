# martian56/redcell

⭐ 540 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**给授权安全测试者：LLM agent 团队在 Kali 容器中端到端执行渗透测试并出报告**

REDCELL 由编排器（orchestrator）规划任务并分派给执行 agent，agent 在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具，将结果记录为 findings、loot 与攻击面。运行通过 LangGraph plan/act 循环驱动，每步有 checkpoint 可断点续跑；操作者经聊天控制台监视并干预运行，包括实时浏览器视图与反向 shell 终端。支持按会话配置执行服务器、模型与出口代理/VPN，报告可导出 PDF/JSON/SARIF。README 明确仅限教育、研究与授权测试使用，运行需 Docker 与 provider API key。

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

- LangGraph 编排器+执行 agent 的多 agent 渗透测试引擎，带 checkpoint 断点恢复
- 模型经 LiteLLM 可插拔，支持 OpenAI/Anthropic/Google/GLM/DeepSeek/Kimi/本地 Ollama 等
- 专用结构化工具解析 nmap/nuclei/Metasploit 输出为攻击面与 findings
- 工具门（tool gate）强制执行 read-only / no exploitation 等规则，被阻动作留日志

## 适用场景

- 对自己拥有或有书面授权的目标系统执行自动化渗透测试
- 对公开 git 仓库或本地目录做源代码安全审查并映射到文件行号
- 用 DVWA/Juice Shop/WebGoat 等本地靶场练习红队流程
- 在操作台实时监视 agent 行为并对结果做人工分拣后导出报告

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 411 --> 551
    line [422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538, 539, 538, 540]
```

2026-11-28 422 → 2026-12-27 540（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c69aab0d8bbe` · [字段定义](../../DATASET.md)*
