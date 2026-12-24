# ashp15205/guardian-runtime

⭐ 21 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ashp15205/guardian-runtime) · [官网](https://ashp15205.github.io/guardian-runtime/) · 个人维护

**本地优先的 AI 安全运行时与 LLM 网关：脱敏、预算与工具管控**

以 Python SDK 与本地 HTTP 网关形式运行，在 AI 流量到达外部模型提供方之前进行检查：本地检测并脱敏或阻断 secrets 与 PII（可选 Presidio 扩展）、执行日/月/会话级 token 与成本预算、通过严格校验的 YAML 策略给出 allow/deny/approval_required 的确定性工具决策，并在本地记录用量、成本与违规。提供 OpenAI/Anthropic 兼容及原生 Gemini 代理路由，通过代理配置接入 Cursor、Windsurf、Aider、Claude Code 等工具。文件系统、shell、MCP 治理等为规划中功能，非已完成特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 secrets/PII 检测与脱敏或阻断策略，默认无云端遥测
- OpenAI/Anthropic 兼容与原生 Gemini 代理路由及成本预算限制
- 严格 YAML 策略校验与确定性工具决策（allow/deny/approval_required）
- Python SDK 与 CLI（proxy/init/validate）两种使用方式

## 适用场景

- agent 需要访问凭据或个人数据时在本地拦截脱敏
- 多个模型提供方流量统一走一个网关并控制预算
- 为 agent 治理建立严格的工具调用策略与本地审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L18: Guardian Runtime is an offline-first Python SDK and local HTTP gateway that inspects AI traffic before it reaches e
> L54: Guardian is a **governance layer**, not an agent orchestrator. It does not replace Claude Code, Cursor, LangGraph, 
> L152: |OpenAI, Anthropic, and native Gemini traffic|Supported|

## 星数曲线

```mermaid
xychart-beta
    title "ashp15205/guardian-runtime 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be33aff8b2a5` · [字段定义](../../DATASET.md)*
