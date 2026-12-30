# martian56/redcell

⭐ 559 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**授权渗透测试的 LLM 多智能体自动化平台：跑完测试并写报告**

REDCELL 由编排者与执行者两类 LLM agent 组成，在 Kali 容器内通过 docker exec 运行 nmap、nuclei、Metasploit 等真实工具完成渗透测试，并在控制台以聊天、活动流、agent 图、发现表与浏览器实况呈现过程。采用 LangGraph plan/act 循环，模型经 LiteLLM 可插拔，运行逐步 checkpoint 可断点恢复；支持只读/禁利用的工具级硬限制、playbook 编辑与代码审计会话，最终导出 PDF/JSON/SARIF 报告。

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

- LangGraph plan/act 多 agent 引擎，编排者分派目标、执行者运行 shell 工具并记录发现
- 模型经 LiteLLM 可插拔，指向 OpenAI/Anthropic/DeepSeek/Ollama 等
- 工具级硬限制（read-only / no exploitation 在工具门强制拦截并记录）
- 报告导出 PDF + JSON + SARIF，含执行摘要与方法论

## 适用场景

- 对自己拥有书面授权的系统做自动化渗透测试
- 在本地 DVWA/Juice Shop/WebGoat 靶场练习安全测试
- 对公开 git 仓库或本地代码做源码安全审查

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 424 --> 571
    line [436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528, 529, 531, 538, 539, 538, 540, 545, 559]
```

2026-12-01 436 → 2026-12-30 559（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0214626d973a` · [字段定义](../../DATASET.md)*
