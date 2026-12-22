# starci183/starci-harness

⭐ 19 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/starci183/starci-harness) · 个人维护

**为 AI 编码 agent 提供任务契约与干净检出的机器验证门**

以 `starci` CLI 为核心的 harness：给每个 agent 任务写契约（可写路径、输入、检查清单、预算），worker 完成后在干净 checkout 上重放检查，绿了才落到工作流分支。任务以 git worktree 隔离并行，workflow 为任务图，状态记录在仓库外的 SQLite 账本中。经 npm 发布 CLI 与一系列 lint/配置包，另有 Tauri 桌面应用（Windows/macOS）；Orca runner 需 Orca，`uat run` 需 Docker，部分动词尚未构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务契约 + 干净 checkout 重放检查，工作者与判定者分离
- workflow 任务图，每任务独立 git worktree 可并行写同一路径
- SQLite 账本存于仓库外，会话关闭后运行仍可恢复
- 附带 OpenAI 兼容调用的多 provider 路由器 @starci/ai-router

## 适用场景

- 让 AI agent 写代码，机器检查通过后再合并
- 将多任务工作流拆给多个 agent worker 执行并记账
- 为 agent 应用统一管理多 provider/多模型的调用路由

## 场景标签

`编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: AI agents write code fast and check it badly. The StarCi harness gives every piece of agent work a contract of
> L14: never judges it. It is one command line, `starci`, that records every task and workflow in SQLite ledgers outside
> L97: worker seats launched through Orca, routed to an agent and model by ops/routing.yaml; under the

## 星数曲线

```mermaid
xychart-beta
    title "starci183/starci-harness 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-11-23 17 → 2026-12-22 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a919702aeb36` · [字段定义](../../DATASET.md)*
