# martian56/redcell

⭐ 526 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**AI agent 平台：在 Kali 容器内自主完成渗透测试并生成报告**

REDCELL 编排一组 LLM agent 执行渗透测试：orchestrator 通过 LangGraph plan/act 循环分配目标，executor agent 在 Kali 容器内经 docker exec 运行 nmap、nuclei、Metasploit、sqlmap 等真实工具并记录发现；模型经 LiteLLM 可插拔，支持 OpenAI、Anthropic、DeepSeek、Ollama 等。操作台提供聊天驱动、agent 浏览器直播、reverse shell 终端、findings 分诊，报告由模型生成并导出 PDF/JSON/SARIF。运行按检查点续跑，可用 REDCELL_RUN_MODE=sim 干跑。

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

- LangGraph plan/act 多 agent 引擎，orchestrator 委派 executor 运行 shell 工具
- 工具经 docker exec 在 Kali 容器内真实执行，支持本地或 SSH 远程服务器
- 模型经 LiteLLM 可插拔，每个 run 带检查点可崩溃续跑
- 报告导出 PDF/JSON/SARIF，代码扫描会话可将发现映射到文件与行

## 适用场景

- 对自有系统或授权范围执行端到端渗透测试
- 用 DVWA、Juice Shop、WebGoat 等本地靶场练习
- 对公开 git 仓库或本地目录做源码安全审查
- 生成含执行摘要与修复建议的渗透测试报告

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L28: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca
> L32: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 403 --> 537
    line [414, 416, 415, 417, 418, 419, 422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526]
```

2026-11-20 414 → 2026-12-19 526（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `43db776a124e` · [字段定义](../../DATASET.md)*
