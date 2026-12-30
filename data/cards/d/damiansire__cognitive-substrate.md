# damiansire/cognitive-substrate

⭐ 28 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/damiansire/cognitive-substrate) · 个人维护

**文件系统优先的 Gemini 驱动 agentic 任务运行器**

TypeScript 编写的本地 agentic 任务运行器：用户在 workspace 中给出 goal.md，引擎将其分解为任务队列，由沙箱化工具调用 agent 执行，验证结果并把证据写入 runs/ 目录。所有状态以可读可编辑的 markdown 文件保存（goal/tasks/knowledge/dashboard），无 API key 时可运行确定性模拟模式。提供 CLI、TUI 与 Angular web 仪表盘三种界面，支持多 workspace 并行 daemon、审批队列、任务预算、多机协调与 eval 基准。原生 shell 模式不构成安全边界，容器沙箱为可选开关。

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

- 全部状态为本地 markdown 文件，可读可审计可编辑
- 沙箱化工具调用 agent，路径限制 symlink-aware，Docker 容器执行可选
- 确定性检查加 LLM verifier 的证据式验证，每轮写入 run.json 与 summary.md
- npm run eval 提供 pass@1/时间/成本指标并 gate CI

## 适用场景

- 把目标写成 markdown 让 agent 分解执行并留下证据轨迹
- 本地多机环境下用协调服务器安全分发任务给多个 worker
- 为 agent 行为做回归/对抗性评测并接入 CI

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: A lightweight, local, **filesystem-first agentic task runner** built in TypeScript and
> L22: - **Sandboxed tool-calling agent.** The agent reads/writes files and runs shell commands

## 星数曲线

```mermaid
xychart-beta
    title "damiansire/cognitive-substrate 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-01 28 → 2026-12-30 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f5e3d98b9898` · [字段定义](../../DATASET.md)*
