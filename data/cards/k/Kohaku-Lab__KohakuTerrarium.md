# Kohaku-Lab/KohakuTerrarium

⭐ 561 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**Python 多智能体框架：构建、运行、组合独立 agent 与团队**

定位为 agent 框架而非 agent 产品：把控制循环、工具分发、触发器、子代理、会话持久化、多代理接线等底层组件集中到一个运行时，新 agent 形态通过配置文件与少量自定义模块实现。核心抽象为 creature（独立 agent，含六模块），由 Terrarium 图引擎托管，上层 Studio 提供目录、会话与 Web/桌面/API 管理面，可选 Laboratory 层跨机部署。通过 pip 安装，提供 CLI、TUI、Web 仪表盘与桌面应用，支持 MCP 服务器接入、会话持久化与恢复、包系统与市场，部署路径含 Docker、systemd 与反向代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- creature 六模块模型（controller/input/output/tool/trigger/sub-agent）为一级抽象
- 内置会话持久化与恢复，kt resume 续跑、SessionReader 离线回放
- MCP 支持：按 agent 或全局连接 stdio / streamable-HTTP 服务器
- 组合代数（>>, &, |, *, .iterate）将 agent 拼接为管道

## 适用场景

- 需要新 agent 形态而不想从零重写运行时
- 用 Python 把 agent 嵌入批处理任务、机器人或流水线
- 组合多 agent 团队并做拓扑与生命周期管理
- 在多台机器上部署分布式 agent 工作负载

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L45: KohakuTerrarium is a framework for building agents, not another agent.
> L62: |**Agent**|***kt-biome***, Claude Code, Codex, OpenCode, OpenClaw, Hermes Agent…|***KohakuTerrarium***, smolagents|
> L87: - **MCP support.** Connect stdio / streamable-HTTP MCP servers per-agent or globally; four meta-tools keep the prom

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 13 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 550 --> 562
    line [551, 553, 554, 555, 556, 555, 556, 557, 558, 559, 560, 561, 561]
```

2026-11-15 551 → 2026-12-14 561（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `aa94d9326fe4` · [字段定义](../../DATASET.md)*
