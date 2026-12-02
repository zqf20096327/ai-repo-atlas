# JeiKeiLim/tenet

⭐ 95 · TypeScript · 推送 2026-11-26 · [GitHub](https://github.com/JeiKeiLim/tenet) · 个人维护

**面向长时自主开发周期的 AI 编码 agent 编排框架**

Tenet 是一个运行在 Claude Code、OpenCode、Codex 等编码 agent 之上的编排层：通过访谈生成规格说明，将工作分解为 DAG 任务图并按模型能力调整粒度，逐任务执行并以独立 critic（代码/测试/交互 e2e 及自定义 critic）评估，支持 12 小时以上长时运行、崩溃恢复与心跳停滞检测，并将项目文档（doctrine）在运行间自我修正。以 npm 包形式全局安装，含 CLI 与 20 个工具的 MCP Server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec 驱动的 DAG 任务编排，粒度随 frontier/local 模型分层自适应
- 3 个内置独立 critic 管线（代码、测试、交互 e2e），critic 集可通过 .tenet/critics.json 配置
- MCP Server 提供 20 个工具（Zod 校验），CLI 含 init/serve/status/config/db
- 项目 doctrine 漂移检测与自动整合修订

## 适用场景

- 用编码 agent 连续运行多小时的大型功能开发
- 让较弱本地模型按细粒度计划执行而不偏离规格
- 在 Claude Code / OpenCode / Codex 之间切换 agent 并保留项目状态

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: AI coding agents are powerful but short-lived — they lose context, drift off-spec, skip tests, and can't hold a mult
> L26: - **Agent-agnostic.** Claude Code, OpenCode, and Codex. Switch agents mid-project without losing state.
> L122: Four layers: **Core** (DAG execution, heartbeat stall detection, retry, server-ID crash recovery) · **Adapters** (

## 星数曲线

```mermaid
xychart-beta
    title "JeiKeiLim/tenet 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-11", "2026-11-20", "2026-11-30", "2026-12-02"]
    y-axis "stars" 92 --> 96
    line [94, 93, 94, 95, 93, 95, 95]
```

2026-10-30 94 → 2026-12-02 95（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `573c50d968ae` · [字段定义](../../DATASET.md)*
