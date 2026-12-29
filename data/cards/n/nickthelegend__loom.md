# nickthelegend/loom

⭐ 14 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nickthelegend/loom) · 个人维护

**给多 coding agent 用户统一共享记忆与任务交接的本地控制面**

以 CLI 与本地 daemon 形式运行的编码 agent 编排层：将 Claude Code、Codex、OpenCode、Grok Code、Antigravity 等各自的记忆文件汇成一条共享会话线程，支持跨 agent 的接力交接、任务中断后的自动续接、对 agent 回复中"测试通过"声明的三重核验（声明内容、实际执行命令与退出码、干净 worktree 重跑），并导出 OpenTelemetry 指标供内置 Observatory 查看。面向同时使用多个 coding agent 的开发者，提供离线演示模式、npm 全局安装与团队邀请链接机制。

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

- 跨 agent 共享记忆线程与接力交接
- Quota Relay：限额触发时自动移交任务给其他 agent
- loom proof 三重核验 agent 的"测试通过"声明
- OpenTelemetry 导出与内置 Observatory 界面

## 适用场景

- 多个 coding agent 之间共享上下文并互相接手任务
- Claude 配额用尽后自动转给 Codex 继续工作
- 核验 agent 是否真的跑完了测试
- 团队通过邀请链接共享仓库与 agent 状态

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: **The shared-memory layer for AI dev environments.** Every coding agent — Claude Code,
> L43: Loom is **not** another IDE. It's the thin layer *between* your agents — the continuity
> L92: `loom setup` prints a checklist with ✓/○ progress and the next command for each

## 星数曲线

```mermaid
xychart-beta
    title "nickthelegend/loom 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8afe0394f477` · [字段定义](../../DATASET.md)*
