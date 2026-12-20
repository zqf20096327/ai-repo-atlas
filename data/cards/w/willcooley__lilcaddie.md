# willcooley/lilcaddie

⭐ 4 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/willcooley/lilcaddie) · [官网](https://willcooley.github.io/lilcaddie/) · 个人维护

**为编程 agent 提供循环状态、门禁与记忆的控制平面**

LilCaddie 以 MCP 服务器、hooks 和命令行的形式，在 agent harness 之外用 SQLite 保存循环状态、门禁和记忆，使同一项工作可跨 Claude Code、Codex、Gemini CLI、OpenCode 与 GitHub Copilot CLI 延续。门禁由 lilcaddie 自行运行（命令退出码、文件、证据记录），agent 需通过 advance 请求推进；另提供 hash 链式 ledger、只读 dashboard、沙箱运行、签署审批与 token 用量统计。通过 npm 全局安装，lilcaddie install 会向各 harness 的设置写入 MCP 服务器、hooks 与命令。README 自述状态为 early，仅 Claude Code 经过实际驱动验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 SQLite 在 harness 外保存循环状态、门禁与记忆，可跨多个 harness 接续
- 门禁由 lilcaddie 自行运行而非由 agent 报告，含确定性检查与证据记录
- append-only、hash 链式 ledger，支持 ledger verify 校验
- trust/approve/reject 等命令拒绝在 agent 进程内运行，hooks fail open

## 适用场景

- 让编程 agent 长时间运行任务，仅在需要人工决策时停下来
- 跨多个 agent 工具接续同一项工作并保留其上下文与经验
- 在无人值守运行中对 agent 的工作做门禁与审批管理

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: It is the control plane for coding agents: an MCP server, hooks and a command
> L26: through MCP, hooks, skills and commands. The harness still runs the model; LilCaddie is the
> L40: > **Status: early.** It is on npm as `lilcaddie`. Claude Code is

## 星数曲线

```mermaid
xychart-beta
    title "willcooley/lilcaddie 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d87a81dfe7cb` · [字段定义](../../DATASET.md)*
