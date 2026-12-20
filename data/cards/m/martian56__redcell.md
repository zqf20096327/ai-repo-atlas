# martian56/redcell

⭐ 528 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**给安全测试人员的自动化渗透测试 AI agent 平台**

REDCELL 让一组 LLM agent 在 Kali 容器内端到端执行授权渗透测试：编排器用 LangGraph 规划任务并分派给执行 agent，后者运行 nmap、nuclei、Metasploit 等真实工具并记录 findings。操作员通过聊天界面观察并干预运行，支持 agent 驱动 Chromium 浏览器、反向 shell 终端、网络跳板，最终生成 PDF/JSON/SARIF 报告。模型经 LiteLLM 可插拔，每次运行有检查点可断点续跑。架构为 FastAPI + React + PostgreSQL + Redis，要求 Docker 运行，仅供授权测试场景。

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

- LangGraph plan/act 多 agent 引擎，orchestrator 分派任务给 executor
- 经 LiteLLM 可插拔模型：OpenAI/Anthropic/Google/GLM/DeepSeek/Ollama 等
- Kali 容器内真实工具执行，含 agent 浏览器、反向 shell 与 SOCKS 隧道跳板
- 导出 PDF/JSON/SARIF 报告，检查点续跑与工具级 run 限制

## 适用场景

- 对自己拥有或有书面授权的系统做自动化渗透测试
- 对公开 git 仓库或本地目录做源代码安全审查
- 用内置漏洞靶场（DVWA/Juice Shop/WebGoat）练习安全测试

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca
> L38: - **Multi-agent engine.** A LangGraph plan/act loop. The orchestrator delegates objectives to executor agents that 

## 星数曲线

```mermaid
xychart-beta
    title "martian56/redcell 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 404 --> 539
    line [416, 415, 417, 418, 419, 422, 423, 436, 493, 503, 506, 509, 510, 511, 512, 513, 515, 518, 519, 521, 523, 525, 524, 526, 528]
```

2026-11-21 416 → 2026-12-20 528（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `855e370a3439` · [字段定义](../../DATASET.md)*
