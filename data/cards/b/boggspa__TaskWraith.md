# boggspa/TaskWraith

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/boggspa/TaskWraith) · 个人维护

**本地优先桌面端编码 Agent 编排工作台**

TaskWraith 是一个本地优先的桌面应用（Electron，macOS/Windows/Linux，Apache-2.0），用于在同一界面运行与审查多个编码 Agent：支持为每个 Agent 席位设置权限姿态与审批机制，多个 Agent 可在共享转录中协作（Ensemble），提供 diff 审查、工作区时间线与本地历史存储。需自行安装并登录各 provider 的 CLI 或账号，亦支持本地 Ollama 模型；可下载校验过的安装包或用 Node.js 22+ 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 provider 编码 Agent 在同一桌面应用与共享转录中协作
- 每个 Agent 席位可配置权限与审批，改动经 diff 审查后落地
- 本地历史与审批记录保存在用户机器上
- 支持本地 Ollama 模型作为接入选项

## 适用场景

- 在同一个界面中并行运行多个编码 Agent 并统一审查其改动
- 为不同 Agent 分配不同权限，先只读试用再逐步放开
- 在本地保存工作区历史与审批记录

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A local-first desktop workbench for running and reviewing AI coding agents
> L26: TaskWraith coordinates coding agents from multiple providers in one desktop app.
> L58:  authentication. Local Ollama models are supported too. Check the

## 星数曲线

```mermaid
xychart-beta
    title "boggspa/TaskWraith 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `87b483fad6b8` · [字段定义](../../DATASET.md)*
