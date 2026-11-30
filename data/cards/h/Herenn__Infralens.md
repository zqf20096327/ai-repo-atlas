# Herenn/Infralens

⭐ 77 · Go · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/Herenn/Infralens) · 个人维护

**用 eBPF 自动发现并可视化 Kubernetes 服务通信的观测工具**

InfraLens 是基于 eBPF 的可观测性工具：每节点部署一个 agent，在内核挂探针捕获 TCP/UDP 连接与进程上下文，无需代码改动、sidecar 或 SDK；backend 聚合事件、解析 Kubernetes IP 为 Pod/Service 名并做服务指纹识别，frontend 用 React Flow 渲染实时拓扑。提供拓扑历史时间旅行、diff、漂移通知、爆炸半径与孤儿服务检测。集成 LLM 生成服务文档（云端或本地模型），并暴露只读 MCP 端点供 AI 助手查询拓扑。要求 Linux 内核 5.8+ 且带 BTF；另有无需 Linux/eBPF 的演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- eBPF 内核级捕获 TCP+UDP（IPv4/IPv6）连接，无需代码改动与 sidecar
- 服务指纹识别，识别 PostgreSQL、Redis、Kafka 等服务
- AI 生成服务文档，支持 OpenAI/Anthropic/Gemini 或本地 Ollama/LM Studio
- MCP 只读端点供 Claude Code、Cursor 等客户端查询拓扑与爆炸半径

## 适用场景

- 接手陌生集群时快速弄清服务间实际通信关系
- 不改动代码即可监控数据库、队列、DNS 等非 HTTP 流量
- 让 AI 助手回答依赖、故障影响与架构漂移问题
- 发现孤儿服务与闲置开销的清理候选

## 场景标签

 · 领域:DevOps/基础设施可观测性

## 证据(README 行号)

> L5: InfraLens uses eBPF to discover and visualize service-to-service communication in real time,
> L58: - 🧠 **AI-generated docs** — click any service and get architecture, security, and performance analysis (OpenAI, Ant
> L59: - 🔌 **MCP server** — ask Claude Code, Cursor, or any MCP client "what calls payments-db?" — read-only topology tool

## 星数曲线

```mermaid
xychart-beta
    title "Herenn/Infralens 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-11-06", "2026-11-08", "2026-11-23", "2026-11-30"]
    y-axis "stars" 68 --> 78
    line [69, 70, 76, 77, 77]
```

2026-10-28 69 → 2026-11-30 77（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ac45167294ca` · [字段定义](../../DATASET.md)*
