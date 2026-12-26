# HexamindOrganisation/hexgate

⭐ 30 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HexamindOrganisation/hexgate) · [官网](https://hexgate.ai) · 组织维护

**为 AI agent 提供工具调用级运行时授权与审计的 SDK**

Hexgate 提供 AI agent 的运行时授权基础设施：在每次工具调用时按调用者身份、角色与参数判定 allow/deny/approval-required，并将决策记录到审计日志。包含 Python SDK（可包装既有 agent 或原生构建）与可选平台（FastAPI 控制面板 + React 仪表盘，支持 Cloud 托管或自托管，签发 WASM 策略包）。提供 OpenAI Agents、LangChain/LangGraph、Google ADK、Pydantic AI 框架适配器与 MCP server 包装，支持本地 YAML 策略离线测试。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次工具调用按角色与参数做 allow/deny/approval 决策并写入审计日志
- 无需模型与 API key 的本地策略测试（hexgate policy test）
- 支持 Hexgate Cloud 托管与自托管控制面板两种部署
- 覆盖 OpenAI Agents、LangChain/LangGraph、Google ADK、Pydantic AI 与 MCP server

## 适用场景

- 为多角色 agent 应用按用户身份限制工具调用
- 对 agent 的敏感操作（如退款）要求人工审批
- 在生产环境集中编辑并签名分发策略包
- 为 agent 行为保留完整审计追踪

## 场景标签

 · 领域:AI agent 基础设施/安全授权

## 证据(README 行号)

> L5: **Runtime authorization for AI agents.**
> L22: - **`hexgate` — the SDK.** A Python runtime that gates every tool call through a typed `Decision` (allow / deny / a
> L65: |Framework adapters|OpenAI Agents, LangChain/LangGraph, Google ADK, Pydantic AI.|

## 星数曲线

```mermaid
xychart-beta
    title "HexamindOrganisation/hexgate 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-26"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 29, 30, 30]
```

2026-11-27 25 → 2026-12-26 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8a10128d54b` · [字段定义](../../DATASET.md)*
