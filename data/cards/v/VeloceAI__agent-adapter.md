# VeloceAI/agent-adapter

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/VeloceAI/agent-adapter) · [官网](https://agent-adapter.veloceai.in) · 组织维护

**开发者工具 SDK：工具写一次，接入 21 个 agent 框架**

框架无关的 Python SDK（Python 3.11+，Apache-2.0，核心仅依赖 pydantic），把普通 Python 函数转换为 LLM 工具，启动时校验 schema，所有调用经统一 executor 执行审批、预算、守卫、缓存与成本记账。工具可接入 LangChain、CrewAI、ADK 等 21 个框架，也可不经框架单独作为 FastAPI 服务使用；Flow 图可编译为 LangGraph 与 ADK。附带本地 run viewer 与聊天页、MCP/HTTP/A2A/AG-UI 集成、多语言客户端、评测与离线调优模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具一次编写，接入 21 个框架/引擎，框架均为可选 extra
- 统一 executor 提供一次性审批、BudgetHook 预算、成本 ledger 与签名哈希链审计日志
- Flow 图本地运行并可编译到 LangGraph 与 ADK
- 本地 viewer/聊天页（仅绑定 127.0.0.1）与 OpenTelemetry 观测

## 适用场景

- 为多个 agent 框架统一管理工具的审批与预算
- 对风险操作要求人在回路的一次性审批
- 用评测与离线调优流程比较每步模型成本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: It is an open-source, framework-independent Python SDK. It turns your functions into LLM
> L176: |an agent framework|one module and one extra per framework (LangGraph, ADK, LangChain, MCP, OpenAI Agents SDK, Pyd

## 星数曲线

```mermaid
xychart-beta
    title "VeloceAI/agent-adapter 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a7b43703a465` · [字段定义](../../DATASET.md)*
