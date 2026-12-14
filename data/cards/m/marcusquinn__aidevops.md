# marcusquinn/aidevops

⭐ 486 · Shell · MIT · 推送 2026-12-14 · [GitHub](https://github.com/marcusquinn/aidevops) · [官网](https://www.aidevops.sh) · 个人维护

**OpenCode 插件与 AI DevOps 框架：从意图到验证交付的 agent 自动化**

aidevops.sh 是 OpenCode 插件形态的 AI DevOps 框架，包含 17 个主 agent、2,250+ 子 agent、2,210+ helper 脚本和 111 个 slash 命令，覆盖软件交付、基础设施、业务、营销、内容与研究生产。核心机制包括按需加载上下文、模型路由（simple/standard/thinking 分层）、后果性操作的审批门控、证据留存与密钥隔离；通过 Pulse 调度器实现无人值守 worker 分发与自动更新。安装方式为 Homebrew 或 npm 全局安装，依赖 OpenCode 运行时，支持 Claude Code 与 Codex CLI 作为交互运行时。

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

- 17 主 agent + 2,256 子 agent + 2,218 helper 脚本的可审计源清单
- provider 中立的模型路由：simple/standard/thinking 工作负载分层
- Pulse 每 2 分钟调度 headless worker，按 repos.json 中的 pulse 标记分发
- 安全机制：密钥隔离、提示注入防御、source-access 审批与审计追踪

## 适用场景

- 在团队仓库中用 AI agent 完成从计划到 PR 的完整交付流程
- 为多个项目配置无人值守的定时 worker 与例程任务
- 统一管理多 provider 账号池并按速率限制轮转
- 将业务、营销、基础设施运维纳入同一套 agent 工作流

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **aidevops.sh** is an OpenCode
> L8: workflows, model routing, operational automation, and service integrations for
> L206: - **Routing:** provider-neutral `simple`, `standard`, and `thinking` workload tiers

## 星数曲线

```mermaid
xychart-beta
    title "marcusquinn/aidevops 星数(近 19 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 452 --> 488
    line [455, 456, 467, 468, 469, 470, 471, 473, 474, 476, 477, 478, 481, 482, 483, 484, 483, 484, 485]
```

2026-11-15 455 → 2026-12-14 485（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b71f67f2feb9` · [字段定义](../../DATASET.md)*
