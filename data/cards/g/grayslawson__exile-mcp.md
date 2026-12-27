# grayslawson/exile-mcp

⭐ 14 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/grayslawson/exile-mcp) · [官网](https://grayslawson.github.io/exile-mcp/) · 个人维护

**给任意 AI Agent 接入 PoE2 1.0 游戏知识引擎的 MCP 工具包**

面向 AI Agent、IDE 与开发者的《流放之路 2》1.0 数据与计算引擎，以 MCP 服务、HTTP/OpenAPI REST、SDK 适配器与 CLI 多种形态提供。核心机制：零运行时 npm 依赖，仅用 Node 内置模块实现离线确定性计算（Bellman SSP MDP 打造规划、Pareto 升级路线、零误报正则编译、零配比定价），数据源为公开只读订阅源（poe.ninja、poe2scout、YouTube RSS、Reddit），不读游戏内存、不注入、不自动化输入。提供 31 个 MCP 工具、8 个资源与 6 个提示模板，并带 init 命令向 14 类客户端写入配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 个 MCP 工具 + 8 资源 + 6 提示模板，支持 MCP 2026-07-28 规范
- 零运行时依赖的离线确定性计算：SSP MDP 打造规划、零误报 Waystone 正则、零配比定价
- 一条 init 命令向 Claude/Cursor/VS Code/Hermes/OpenClaw 等 14 类客户端写入配置
- 提供 Docker 镜像、Nix Flake、Helm/Kustomize/Flux 等 Kubernetes 部署方式

## 适用场景

- 让 Claude Code 等 Agent 中途指导我的打造（craft）操作
- 在 Trade2 无可比项时给稀有装备做定价评估
- 为团队/家庭实验室部署共享的 MCP 游戏数据服务
- 用 CLI 直接生成打造计划、交易链接与过滤正则

## 场景标签

 · 领域:游戏/AI Agent 工具

## 证据(README 行号)

> L18: It gives any AI agent, IDE, bot, or developer exact Bellman SSP MDP crafting plans, mid-craft `Ctrl+C` guidance, Pa
> L19: Connect over stdio MCP, hardened Streamable HTTP + OpenAPI 3.1.0 REST, OpenAI/Anthropic function adapters, cross-ag
> L7:  MCP 31 Tools 8 Resources 6 Prompts

## 星数曲线

```mermaid
xychart-beta
    title "grayslawson/exile-mcp 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 15
    line [3, 4, 5, 7, 8, 10, 12, 13, 14, 14]
```

2026-12-14 3 → 2026-12-27 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `217178b6e5d7` · [字段定义](../../DATASET.md)*
