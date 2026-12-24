# FootprintAI/Containarium

⭐ 324 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/FootprintAI/Containarium) · [官网](https://containarium.dev) · 组织维护

**给 AI agent 提供持久隔离沙箱运行环境的自托管 runtime**

自托管的 agent 运行时：为每个 agent 分配一个持久、可通过 SSH 访问的非特权容器，提供租户级 eBPF 出口策略、审计日志与模型网关（provider API key 不进入沙箱）。平台可部署在 LXC 或 Kubernetes 上，管理面通过 MCP server 暴露；容器内另有一个 agent-box MCP server，供 agent 执行 shell、读写文件。提供 CLI 与安装脚本，托管云与自建 VM 两种路径；README 注明租户间隔离默认未开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 一个持久 SSH 可达的非特权容器沙箱
- per-tenant eBPF 出口策略与审计日志，模型网关隔离 provider API key
- Kubernetes + LXC 双后端，管理面与容器内 MCP server 各一套
- code run/attach 提供可断线重连的字节精确日志回放

## 适用场景

- 给 coding agent 提供不污染本机的持久开发/构建环境
- 在自建 VM 上为团队托管 agent 沙箱并控制出网策略
- 让 agent 在服务器上长跑任务，本地断开后继续附着查看

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The open-source, self-hostable agent runtime for AI agents.**
> L43: AI agents are increasingly the primary user of dev infrastructure. They
> L59: platform on LXC or Kubernetes, exposes its admin surface over MCP, and

## 星数曲线

```mermaid
xychart-beta
    title "FootprintAI/Containarium 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 317 --> 326
    line [318, 319, 320, 321, 323, 325, 324, 324]
```

2026-11-25 318 → 2026-12-24 324（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `de3da3e0854c` · [字段定义](../../DATASET.md)*
