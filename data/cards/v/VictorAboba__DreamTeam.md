# VictorAboba/DreamTeam

⭐ 35 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/VictorAboba/DreamTeam) · 个人维护 · 中文 README

**给开发者的无领导自组织 AI agent 集群：共享任务板协作完成目标**

一个自组织、无编排者的多 agent 集群工具：用户给出目标后，多个 agent 在共享看板上认领任务（原子认领、依赖阻塞）、互相评审、在任务线程与私信中沟通，并共享一个 git 工作区。agent 可用 mcp_create 自行编写 MCP 工具服务器并登记入库；整个集群本身也是 MCP 服务器，Claude Code 可作为其用户接入或在集群内作为成员加入。每步执行生成含 LLM 调用、token、成本、延迟的 trace。会话数据存于单个 SQLite 文件，重启后续跑，可在 Docker 沙箱中运行。需 Python 3.11+、uv、git 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无编排者的共享任务板协作：原子认领、依赖阻塞、独立评审
- agent 通过 mcp_create 自行编写 MCP 工具服务器并登记复用
- 集群本身作为 MCP 服务器，Claude Code 可接入使用或加入
- 每个 agent 支持不同模型，token/美元逐 agent 记账与预算暂停

## 适用场景

- 下达一个编程目标，让 agent 团队自动规划、分工并互相评审完成
- 通过 Claude Code 以自然语言查看和控制集群、批准评审
- 在 Docker 沙箱中无人值守地运行长任务

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A self-organizing swarm of AI agents with no leader.** You give the swarm a goal; agents with human names
> L44: - **Any model.** Claude, OpenAI, OpenRouter, Ollama, vLLM, LM Studio or any OpenAI-compatible endpoint, with a

## 星数曲线

```mermaid
xychart-beta
    title "VictorAboba/DreamTeam 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-08"]
    y-axis "stars" 25 --> 36
    line [26, 29, 30, 32, 33, 34, 35, 35]
```

2026-11-08 26 → 2026-12-08 35（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a80f86b3555c` · [字段定义](../../DATASET.md)*
