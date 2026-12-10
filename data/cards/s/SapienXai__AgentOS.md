# SapienXai/AgentOS

⭐ 145 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/SapienXai/AgentOS) · [官网](https://agentos.sapienx.app/) · 组织维护

**为 OpenClaw 提供 Agent 团队运营控制台的操作系统层**

AgentOS 是面向 OpenClaw 运行时的开源控制层，以 Web 界面形式提供工作区、数字工人、任务、模型、通道与审批的集中管理：用户可创建带身份、策略、记忆和模型访问的 worker，派发即时/定时/周期任务，查看运行记录、transcript、token 用量与产出文件。底层由 OpenClaw Gateway 负责 agent 运行与执行原语，AgentOS 自身不执行推理；安装方式含 GitHub releases 的 macOS/Windows/Linux CLI 安装包、npm 全局包，以及 Railway 一键部署模板（含独立 browser-worker 服务与持久卷）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区/worker/任务的集中创建、派发与运行状态检视
- 通过 Setup Center 连接模型 provider 并验证可用性
- 提供 ClawHub 官方 OpenClaw 插件，委托原生 CLI 而非内嵌第二套运行时
- Railway 部署模板含持久卷、密钥生成与私有网络配置

## 适用场景

- 把多个 OpenClaw agent 组织成带审批边界的工作团队
- 从单一界面查看 agent 任务的运行状态、token 用量与产出
- 用 Railway 快速部署带浏览器能力的 AgentOS 服务

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L8:  AgentOS is an open-source operating layer for building and running teams of digital workers.
> L11:  Powered by OpenClaw as the agent runtime.
> L250: |AgentOS|Organizes workers and workspaces, presents live state, dispatches work, and provides control and diagnost

## 星数曲线

```mermaid
xychart-beta
    title "SapienXai/AgentOS 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 132 --> 146
    line [133, 134, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 145]
```

2026-11-11 133 → 2026-12-10 145（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0b8150eb328c` · [字段定义](../../DATASET.md)*
