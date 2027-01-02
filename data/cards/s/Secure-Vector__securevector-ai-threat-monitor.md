# Secure-Vector/securevector-ai-threat-monitor

⭐ 15 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Secure-Vector/securevector-ai-threat-monitor) · [官网](https://securevector.io) · 组织维护

**给 AI Agent 提供本地工具调用审计与拦截的监控应用**

本地优先的 AI Agent 安全与可观测性工具：把每次模型调用与工具调用记录到统一时间线，按 allow/block/log_only 策略执行，覆盖 OWASP LLM Top 10 等 108 条规则并带可选离线 ML 检测层。以桌面/Web 应用（127.0.0.1:8741）提供，支持 pip、npm、二进制安装包与 Terraform 自托管；通过插件接入 Claude Code、Codex 等编码 agent，通过 SDK 接入 LangGraph/LangChain/CrewAI。所有连接器 fail-open，Apache 2.0，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHA-256 哈希链审计日志，每条被拦截动作附证据清单
- 108 条规则覆盖 OWASP LLM Top 10 与 MITRE ATT&CK 映射，加可选离线 ML 模型
- 按工具 allow/block/log_only 策略，被拦截调用转为限时审批请求
- 支持 OpenTelemetry OTLP 接入与 SIEM 转发

## 适用场景

- 给 Claude Code 等编码 agent 的每次工具调用做审计与拦截
- 在 Python/JS agent 中用 guard() 包装工具函数做策略检查
- 本地分析 agent 会话的 token 成本构成
- 满足团队的本地/离线合规审计要求

## 场景标签

`LLM 可观测性` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3:  Security, Observability and Governance for AI Agents
> L45: **LangGraph, LangChain or CrewAI:** use the SDK for your framework (it brings the app with it). It checks every too
> L118: |**Anything that calls an OpenAI-compatible API** (Ollama, Groq, n8n, Dify, any HTTP client)|The LLM proxy: **Conn

## 星数曲线

```mermaid
xychart-beta
    title "Secure-Vector/securevector-ai-threat-monitor 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b27ae40bece6` · [字段定义](../../DATASET.md)*
