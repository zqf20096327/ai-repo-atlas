# martian56/redcell

⭐ 538 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**授权渗透测试的自主 LLM agent 平台：跑完测试并出报告**

REDCELL 由一组 LLM agent 执行渗透测试：orchestrator 通过 LangGraph plan/act 循环规划任务，executor agent 在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具并记录 findings。用户通过 operator console 以聊天驱动和干预运行过程，可实时观看 agent 浏览器与 reverse shell 终端，最后导出 PDF/JSON/SARIF 报告。模型经 LiteLLM 可插拔，支持本地或远程执行服务器、代码审计会话、技术 playbook 编辑与 findings 分诊。仅供授权测试使用。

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

- LangGraph plan/act 多 agent 引擎，orchestrator 委派 executor 执行 shell 工具
- 模型经 LiteLLM 可插拔，支持本地 Ollama 或多家云服务
- 结构化工具将扫描输出直接解析进攻击面与 findings
- 报告导出 PDF + JSON + SARIF，含执行摘要与修复优先级

## 适用场景

- 对自己拥有或获书面授权的系统做自动化渗透测试
- 对公开 git 仓库或本地代码做安全审计并定位到行
- 用内置 DVWA/Juice Shop/WebGoat 练习靶场做研究学习

## 场景标签

`网络安全` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 407 --> 551
    line [419, 422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538, 539, 538]
```

2026-11-27 419 → 2026-12-26 538（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1bd7aa67082e` · [字段定义](../../DATASET.md)*
