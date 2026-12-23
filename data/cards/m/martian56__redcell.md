# martian56/redcell

⭐ 538 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**授权渗透测试的自主 LLM agent 平台，端到端执行并生成报告**

REDCELL 由编排 agent 规划渗透测试任务，交给执行 agent 在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具，并记录攻击面与发现；操作者通过聊天驱动编排器，可实时查看 agent 图、活动流、agent 驱动的浏览器与反弹 shell 终端。模型经 LiteLLM 插拔，支持 OpenAI、Anthropic、Google、GLM、DeepSeek、Kimi 及本地 Ollama。运行按检查点续传，工具门在工具层强制 read-only 等限制。报告导出 PDF/JSON/SARIF。架构为 FastAPI + React + PostgreSQL + Redis，通过 docker compose 运行，仅供授权测试使用。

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

- LangGraph plan/act 多 agent 引擎，编排器分发目标给执行 agent
- 结构化工具集成 nmap/nuclei/Metasploit，自动解析输出为攻击面与发现
- 模型经 LiteLLM 插拔，含本地 Ollama 等多种后端
- 反弹 shell 交互终端、SOCKS 隧道网络跳板、源码审计会话

## 适用场景

- 对自己拥有书面授权的系统执行自动化渗透测试
- 对公开 git 仓库或本地代码做安全审计并定位到文件行
- 本地搭建 DVWA/Juice Shop/WebGoat 等靶场练习

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: REDCELL runs a team of LLM agents through a pentest. An orchestrator plans the engagement and hands objectives to e
> L34: Models are pluggable through LiteLLM, so you can point it at OpenAI, Anthropic, Google, GLM, DeepSeek, Kimi, a loca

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8e8462af36b3` · [字段定义](../../DATASET.md)*
