# martian56/redcell

⭐ 511 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**AI agent 在 Kali 容器中端到端执行渗透测试并生成报告**

面向授权安全测试者的多 agent 渗透测试平台：orchestrator 通过 LangGraph plan/act 循环规划任务，executor agent 在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具，记录 hosts、漏洞与 findings。操作员通过 React 控制台以聊天驱动运行、查看实时 agent 浏览器与 reverse shell 终端，并支持 findings 人工核验去重。模型经 LiteLLM 可插拔，支持断点恢复，报告导出 PDF/JSON/SARIF。技术栈为 FastAPI + PostgreSQL + Redis + MinIO。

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
- Kali 容器内真实执行，支持 docker exec 本地或 SSH 远程服务器
- LiteLLM 模型可插拔（OpenAI/Anthropic/Google/DeepSeek/Ollama 等），运行中途 checkpoint 恢复
- findings 三角验证/去重，报告导出 PDF、JSON、SARIF

## 适用场景

- 对自己的系统或实验环境执行授权的自动化渗透测试
- 用 DVWA、Juice Shop、WebGoat 等靶场练习
- 对公开 git 仓库或本地目录做源码安全审查
- 生成带执行摘要与修复建议的渗透测试报告

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L28: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca
> L32: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 331 --> 527
    line [347, 356, 359, 361, 362, 364, 408, 410, 412, 414, 416, 415, 417, 418, 419, 422, 423, 436, 493, 503, 506, 509, 510, 511]
```

2026-11-07 347 → 2026-12-07 511（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `408ee5220ca8` · [字段定义](../../DATASET.md)*
