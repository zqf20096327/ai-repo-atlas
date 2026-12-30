# agentevals-dev/agentevals

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/agentevals-dev/agentevals) · [官网](https://aevals.ai/) · 组织维护

**给 agent 开发者的 OpenTelemetry 轨迹评测工具**

作为 OTLP 目的地运行的 agent 行为评测框架：接收 agent 已产生的 OpenTelemetry 遥测（HTTP/gRPC、实时或文件），将 GenAI span 与日志事件解析为轮次、工具调用与回答，对照黄金评测集打分，结果以 gen_ai.evaluation.result 事件回传。评测不重跑 agent、不消耗 agent token；提供确定性指标（工具轨迹、回答匹配）、LLM judge 与 rubric、任意语言的自定义评测器。提供 CLI、Web UI、gRPC API、MCP server，可 pip 安装或 Docker/Helm 部署。项目处于活跃开发期，可能存在破坏性变更。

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

- 从已有 OTel 遥测打分，无需重跑 agent 或托管平台
- OTLP HTTP/gRPC 输入，结果以 gen_ai.evaluation.result 事件输出
- 内置指标源自 Google ADK，支持 LLM judge、rubric 与自定义评测器
- CLI/REST/gRPC/Web UI/MCP server 多种运行形态，可离线评测文件

## 适用场景

- 在 CI 中用轨迹文件与阈值门控 agent 部署
- 对已录制 trace 离线重复评测，不消耗 token
- 接入现有 OpenTelemetry 管道，在 Collector 后挂载评测
- 通过 Web UI 实时观察 live agent 会话并打分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: agentevals scores AI agent behavior from the OpenTelemetry telemetry your agent already produces. It is an OTLP des
> L27: * **Gates and judges.** Tool trajectory and response matching for deterministic pass/fail, LLM judges and rubrics f
> L28: * **Local first.** One `pip install`. CLI for CI, web UI for inspection, MCP server for assistants, Helm chart for 

## 星数曲线

```mermaid
xychart-beta
    title "agentevals-dev/agentevals 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-28", "2026-12-30"]
    y-axis "stars" 171 --> 184
    line [172, 176, 177, 178, 179, 180, 181, 183]
```

2026-12-01 172 → 2026-12-30 183（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `66689eb7b2a5` · [字段定义](../../DATASET.md)*
