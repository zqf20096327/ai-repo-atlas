# KevalParikh22/sanchalak

⭐ 3 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/KevalParikh22/sanchalak) · [官网](https://github.com/KevalParikh22/conductor-ai#readme) · 个人维护

**多模型编排器：主 agent 负责规划审查，免费廉价模型写代码**

conductor-ai 是面向 CLI 编码 agent 的多 LLM 编排工具：保留用户使用的控制器 agent（Claude Code、Codex CLI、Antigravity、OpenCode）负责规划、审查与质量把关，将代码编写任务分发给免费 API、本地模型或付费 API。机制包括按角色（build/fix/test/docs/review/ask）的配额感知 fallback 链、每个 agent 的权限沙箱、每任务后运行测试与 git 比对验证、git worktree 并行任务、用量与每日预算记录。当前为 v0.11 公开 alpha，个人维护，日常使用验证在 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 配额感知 fallback：限流时切换模型与 provider，全部失败时控制器自行完成
- 每个 agent 通过其 CLI 自带沙箱获得单次运行的权限规则
- 每个写任务后运行测试/lint，并将 worker 报告与 git 实际变更比对
- 45+ 聊天 API 接入与 12 条路由规则库，支持文件/角色匹配分发

## 适用场景

- 节省主力 agent 的付费配额，把代码编写交给免费或廉价模型
- 一个 provider 限流时自动切换，保持长任务不中断
- 多任务并行开发，各自在独立 git worktree 中执行并验证

## 场景标签

`多智能体` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: Your best agent's quota runs out fast when it types every line, and its strength is judgement: planning, design and
> L42: - **One controller, many workers.** Claude Code by default; Antigravity CLI, Codex CLI or OpenCode can be the contr

## 星数曲线

```mermaid
xychart-beta
    title "KevalParikh22/sanchalak 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cc7b30e8ab1b` · [字段定义](../../DATASET.md)*
