# respawn-llc/kent

⭐ 108 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/respawn-llc/kent) · [官网](https://kent.sh) · 组织维护

**面向专业软件工程的 agentic 编码平台：用工作流图自动完成开发全程**

Kent 将软件构建从想法到部署的流程交给可循环的 agentic graph 执行：工作流支持条件跳转、并行分支、审查与修复循环、人工审批门与脚本节点；agent 可委派子代理、管理 Git worktree、多项目任务看板。产品形态包含桌面应用、远程服务器、TUI 与 CLI，支持 headless 运行与 JSON 输出。可接入订阅账号与 API，支持多 provider 连接与负载均衡。许可证为 AGPL-3.0-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agentic Graph 工作流：条件跳转、并行分支/汇合、审查-修复循环与人工审批门
- 四种形态：桌面应用、远程服务器、TUI、CLI，支持 headless JSON 自动化
- 多 provider 连接、账号负载均衡与配额耗尽自动故障转移
- 子代理委派、上下文压缩与 worktree 管理

## 适用场景

- 让 agent 图自动完成从实现到审查再到修复的整个开发流程
- 同时管理上百个并行 agent 的任务看板
- 通过 CLI 做 headless 自动化集成
- 把简单任务交给本地模型、困难任务交给 API 模型以节省成本

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Kent is a new approach to agentic SWE that allows you to let agents take over the **entire process** of building so
> L53: - Agentic Graphs (aka workflows).
> L103: - Headless runs through the CLI.

## 星数曲线

```mermaid
xychart-beta
    title "respawn-llc/kent 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 89 --> 109
    line [90, 92, 101, 102, 103, 104, 105, 106, 107, 108, 108]
```

2026-12-02 90 → 2026-12-31 108（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `302f611e6803` · [字段定义](../../DATASET.md)*
