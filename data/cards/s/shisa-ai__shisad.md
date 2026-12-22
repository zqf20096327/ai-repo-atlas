# shisa-ai/shisad

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/shisa-ai/shisad) · [官网](https://shisa.ai/) · 组织维护

**安全优先的 AI agent 守护进程：模型提议动作，运行时决定执行**

ShisaD 是一个长驻守护进程框架，将 LLM 连接到工具、文件、网络和消息通道，模型仅提议动作，由运行时按策略检查每项动作：校验工具与参数、限制网络目的地与凭据使用、扫描密钥、对污染内容打标并决定放行/需确认/阻止。内置长期记忆、COMMAND/TASK 会话隔离与摘要防火墙、五个独立监视器检测异常行为、破坏性 shell 命令拦截，以及 Matrix/Discord/Telegram/Slack 消息通道和审计日志、TUI 面板。当前处于活跃开发阶段（v0.8.3），面向开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 策略执行点（PEP）在动作执行前校验工具、参数、权限与网络目的地
- COMMAND/TASK 会话隔离与摘要防火墙阻断不可信内容进入主上下文
- 灵活模型路由：可配置 Shisa、OpenAI、OpenRouter、Google 与本地 vLLM 并按工作负载组合本地/远程模型
- 全面审计日志、TUI 面板与 doctor 诊断

## 适用场景

- 让 agent 常驻处理任务的同时保留逐动作的策略审查与确认
- 通过 Matrix/Discord/Telegram/Slack 与个人 agent 交互并限定允许的用户
- 在运行时防护 prompt injection 与不可信内容，而非削减 agent 能力

## 场景标签

`Agent 框架` `Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Security-first AI agent daemon framework.
> L5: ShisaD is a long-running daemon that connects an LLM to tools, files, networks,
> L84: - **Flexible model routing** — configure Shisa, OpenAI, OpenRouter, Google, and

## 星数曲线

```mermaid
xychart-beta
    title "shisa-ai/shisad 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-23 30 → 2026-12-22 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `56295a0de591` · [字段定义](../../DATASET.md)*
