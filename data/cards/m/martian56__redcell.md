# martian56/redcell

⭐ 559 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/martian56/redcell) · 个人维护

**AI 代理在 Kali 容器中端到端执行渗透测试并生成报告**

REDCELL 运行一组 LLM 代理完成渗透测试：orchestrator 规划任务并分派给 executor 代理，后者在 Kali 容器内运行 nmap、nuclei、Metasploit 等真实工具并记录 findings。引擎为 LangGraph plan/act 循环，模型经 LiteLLM 可插拔（含 OpenAI、Anthropic、DeepSeek、本地 Ollama 等），每次运行有 checkpoint 断点续跑。运营商控制台提供聊天驱动、活动流、代理浏览器实况、reverse shell 终端，报告导出 PDF/JSON/SARIF。仅限授权测试用途，栈为 FastAPI + React + PostgreSQL + Redis。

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

- LangGraph plan/act 多代理引擎，orchestrator 分派目标给 executor 代理
- 模型经 LiteLLM 可插拔，运行逐 checkpoint 可断点恢复
- Kali 容器内执行 nmap/nuclei/Metasploit 等结构化工具并自动解析输出
- run 指令中的 read-only/no-exploitation 限制在工具门强制执行

## 适用场景

- 对自己拥有授权的系统做自动化渗透测试
- 对公开 git 仓库或本地目录做源码安全审查
- 配合 DVWA/Juice Shop/WebGoat 等本地靶场练习

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f1ae7a49e589` · [字段定义](../../DATASET.md)*
