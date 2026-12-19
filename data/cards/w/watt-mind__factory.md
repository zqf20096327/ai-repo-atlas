# watt-mind/factory

⭐ 27 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/watt-mind/factory) · [官网](https://watt-mind.github.io/factory/) · 组织维护

**驱动既有编码 agent 的自治开发循环运行时**

面向已有编码 agent 的开发者，提供围绕 agent 的流程运行时：tracker 作为控制平面、git 为事实来源、CI 作为门禁。每张工单绑定独立 worktree 与验证命令，agent 报告完成后由 factory 重跑验证，合并需 CI 通过加 reviewer 批准。通过 ACP 等接口驱动 Claude Code、Codex、Gemini、Cursor、Pi、Hermes Agent，提供 /factory-* 命令集、专用审查/诊断 agent、Web 操作台与 npm 发布的内核，支持 fork 实例并跟踪上游。首次提交时间为 2026-08-03，README 自述软件尚新、可能有缺陷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一工单一 worktree 一 agent 进程，Owned Paths 不相交才并行
- 每张工单带验证命令，由 factory 重跑而非信任 agent 报告
- 控制平面适配器支持 Linear / GitHub Issues / 内存后端
- SKILL.md 共享格式，内容可移植到 7 种 harness

## 适用场景

- 让编码 agent 按工单自主提 PR，由 CI 与审查把关合并
- 为团队建立多仓库的自治开发流水线与操作台
- 把摩擦记录转化为 harness 改进（factory-friction/retro）

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: A runtime for self-improving agentic loops. Code is the first product line.
> L19: factory drives the coding agents you already use — Claude Code, Codex, Gemini
> L86: - **The gate is CI plus a review**, by an agent or a human, on a real pull

## 星数曲线

```mermaid
xychart-beta
    title "watt-mind/factory 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 28
    line [20, 21, 23, 24, 25, 26, 27, 27]
```

2026-11-20 20 → 2026-12-19 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d7e322770367` · [字段定义](../../DATASET.md)*
