# kyegomez/swarms

⭐ 7,516 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kyegomez/swarms) · [官网](https://docs.swarms.world) · 个人维护

**面向开发者的 Python 多智能体编排框架**

以 Python 库与 CLI 形式提供的多智能体编排框架：Agent 由 LLM、工具与记忆构成，通过 SequentialWorkflow、ConcurrentWorkflow、GraphWorkflow、HierarchicalSwarm、SwarmRouter 等预置架构串联或并行运行多个 Agent；支持 max_loops="auto" 的自主循环、MCP 工具接入与把 Agent 部署为 MCP 服务器，并提供交互式编码代理 swarms code。安装途径为 pip、源码与官方 Docker 镜像，运行需配置 OpenAI/Anthropic 等模型 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 SequentialWorkflow、GraphWorkflow、MixtureOfAgents、HierarchicalSwarm 等 60+ 多智能体架构
- 支持接入 MCP 服务器获取工具，并可通过 MCPDeployer 将 Agent 部署为带鉴权的 MCP 服务器
- swarms code 提供可读写文件并执行 shell 命令的交互式编码代理
- 提供官方 Docker 镜像（linux/amd64 与 linux/arm64）与 swarms[fast] 加速选项

## 适用场景

- 构建研究员+写作者式的多 Agent 顺序流水线
- 用 GraphWorkflow 编排带依赖关系的复杂 Agent 任务
- 把已有 Agent 封装成 MCP 服务器供其他系统调用
- 在项目目录中启动编码代理执行改代码任务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: > Swarms, The Enterprise-Grade Production-Ready Multi-Agent Orchestration Framework
> L21: Build, deploy, and scale high-performance multi-agent systems with Swarms Python, a fast, flexible, and optimized a
> L79: An **Agent** is the fundamental building block of a swarm: an autonomous entity powered by an LLM + Tools + Memory.

## 星数曲线

```mermaid
xychart-beta
    title "kyegomez/swarms 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7408 --> 7519
    line [7417, 7422, 7423, 7426, 7428, 7433, 7439, 7442, 7443, 7445, 7448, 7454, 7462, 7461, 7464, 7474, 7479, 7481, 7484, 7486, 7487, 7490, 7503, 7505, 7510, 7510]
```

2026-12-04 7,417 → 2027-01-02 7,510（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e4ea6c9dbf0e` · [字段定义](../../DATASET.md)*
