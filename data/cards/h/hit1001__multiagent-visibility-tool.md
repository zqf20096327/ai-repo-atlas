# hit1001/multiagent-visibility-tool

⭐ 17 · JavaScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/hit1001/multiagent-visibility-tool) · 个人维护

**多智能体 AI 工作流的本地实时追踪、可视化与调试面板**

面向开发多智能体系统的开发者：在本地运行一个 Node.js 仪表盘，汇聚 agent 活动、模型调用、工具调用、handoff、内存读写、成本与运行历史。接入方式包括 LangChain/AutoGen/CrewAI 的 Python 源码适配器、Node.js 与 Python SDK、可选 MCP 桥接和裸 HTTP 上报。运行数据存于本地 SQLite，默认仅监听 127.0.0.1；支持事件日志与回放、成本估算与告警 webhook、拖拽式 workflow builder 和 JS 插件。启动面板不会自动插桩已有应用，需自行接入适配器或 SDK。0.5.0 之后的 npm 发布可能不含部分新功能，需从仓库安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时拓扑图、模型调用检查器与工具调用追踪
- 运行历史搜索、逐事件回放与双运行对比、JSON 导出
- 按 agent/模型/运行的估算成本分析与延迟统计
- 六种接入路径：三个框架适配器、双 SDK、MCP 桥、HTTP

## 适用场景

- 排查多智能体流程中哪个 agent 失败或上下文出错
- 追踪一次运行的 token、成本与耗时分布
- 配置 token/成本预算与 agent 卡住告警并推送到 Slack/Discord

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L26: terminal output, or reconstructing conversations by hand. **MAVT** brings agent activity, model
> L55: |🔌 **Many ways in**|Adapters for LangChain, AutoGen and CrewAI; SDKs for Node.js and Python; an MCP bridge; plain H
> L127: MAVT runs a local Node.js dashboard server. Adapters and SDKs send observed execution events to

## 星数曲线

```mermaid
xychart-beta
    title "hit1001/multiagent-visibility-tool 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `aa0781130188` · [字段定义](../../DATASET.md)*
