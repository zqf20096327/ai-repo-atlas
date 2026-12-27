# omnirexflora-labs/omnicoreagent

⭐ 256 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/omnirexflora-labs/omnicoreagent) · [官网](https://docs-omnicoreagent.omnirexfloralabs.com/) · 个人维护

**Python Agent 运行时：为无人值守代理提供策略、预算与崩溃恢复治理**

面向无人值守生产负载、RL 评测与受治理自动化的 Python agent 运行时。核心机制：每次工具调用前经过 allow/ask/deny 策略引擎，SQL/Redis/MongoDB 原子预算上限，逐工具 WAL 崩溃恢复（SIGKILL 后不重复非幂等操作），可插拔沙箱（Docker/E2B/Modal/Daytona/Vercel/local），原生 ATIF v2.0 遥测导出至 OTLP/LangSmith/Opik。支持本地与 MCP 工具、子代理、后台事件触发、OmniServe REST/SSE 服务。安装要求 Python 3.12–3.14，需配置 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次工具调用、MCP 服务器、shell 命令、网络请求前执行 allow/ask/deny 策略检查
- 逐工具 WAL 检查点，SIGKILL 后恢复且不重复非幂等副作用
- 美元/令牌/调用/沙箱秒数的原子预算持有，防止并发超支
- 原生 ATIF v2.0 遥测导出（OTLP/LangSmith/Opik/JSONL/Redis Streams）

## 适用场景

- 在无人值守环境中运行带审批门与花费上限的后台代理
- 为 RL 评测生成带结果标注的训练轨迹记录
- 将定时/事件驱动的代理任务接入 Redis Streams 与去重队列
- 通过 OmniServe 以 REST/SSE 暴露代理的运行、审批与预算接口

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: **OmniCoreAgent** is a Python agent runtime built for unattended production workloads, RL evaluation, and governed 
> L26: export LLM_API_KEY=your_api_key      # works with OpenAI, Anthropic, Gemini, Groq, DeepSeek, Mistral, Azure, OpenRo
> L107: |**Governance & Policies**|`allow`, `ask`, and `deny` rules over every tool, MCP server, shell command prefix (AST

## 星数曲线

```mermaid
xychart-beta
    title "omnirexflora-labs/omnicoreagent 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-18", "2026-12-26", "2026-12-27"]
    y-axis "stars" 253 --> 257
    line [254, 255, 256, 256]
```

2026-11-28 254 → 2026-12-27 256（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ac7868c9861f` · [字段定义](../../DATASET.md)*
