# VictorAboba/DreamTeam

⭐ 38 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/VictorAboba/DreamTeam) · 个人维护 · 中文 README

**无领导者的自组织多智能体集群：共享任务板协作完成目标**

以 Python 命令行工具形式提供的多智能体框架：用户给出一个目标，多个具名 agent 在共享任务板上拆解、认领任务并互相评审，或在线程模式下讨论并投票达成目标。agent 可用 mcp_create 自行编写 MCP 工具，集群本身也作为一个 MCP server 供 Claude Code 等客户端连接。每步生成含 LLM 调用、token、成本与延迟的 trace，会话存于单个 SQLite 文件，支持断点续跑与 Docker 沙箱运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无中心编排器：原子认领任务，评审必须由不同成员完成
- agent 自建 MCP 工具并注册进可复用库
- 支持 Claude/OpenAI/OpenRouter/Ollama/vLLM 等 OpenAI 兼容端点，可按 agent 配不同模型
- 全链路 trace 记录 LLM 调用、token、成本与延迟，可导出 JSON

## 适用场景

- 给一个目标让 agent 团队自主拆解并完成软件任务
- 用线程模式做开放性研究讨论并投票收敛
- 通过 MCP 让 Claude Code 观察或加入集群协作
- 在 Docker 沙箱中无人值守跑长任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A self-organizing swarm of AI agents with no leader.** You give the swarm a goal; agents with human names
> L12: The swarm itself is an MCP server, so Claude Code can watch it, steer it, or join it as a member.
> L54: - **Any model.** Claude, OpenAI, OpenRouter, Ollama, vLLM, LM Studio or any OpenAI-compatible endpoint, with a

## 星数曲线

```mermaid
xychart-beta
    title "VictorAboba/DreamTeam 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-12-04 35 → 2027-01-02 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `92203400ca61` · [字段定义](../../DATASET.md)*
