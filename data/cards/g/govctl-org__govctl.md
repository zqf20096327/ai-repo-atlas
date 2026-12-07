# govctl-org/govctl

⭐ 281 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/govctl-org/govctl) · [官网](https://govctl-org.github.io/govctl/) · 组织维护

**为 AI 编码团队提供仓库内治理工件与验证门禁的 CLI**

governance-as-code 的命令行工具，将 AI 辅助开发的治理落为仓库中的 TOML 工件：RFC 描述行为约束、ADR 记录设计决策、工作项跟踪执行与验收标准、可执行验证守卫在完成门禁处强制检查，Conformance Cases 将场景映射到 RFC 条款与守卫。提供 agent 集成命令（doctor/install），为 Claude 与 Codex 通过其原生插件机制安装技能、钩子与审阅角色；另有项目级搜索、依赖与循环执行、TUI 浏览界面，支持存量仓库通过 /migrate 流程增量引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RFC/ADR/工作项/守卫以 TOML 工件存于 gov/ 目录，可在 PR 中 diff 与评审
- 为 Claude 与 Codex 通过原生插件机制安装技能、钩子与 Markdown/只读 TOML 审阅角色
- 验证守卫为可执行检查，在完成门禁运行，支持配置默认集与显式豁免
- 只读交互式 TUI 支持工件浏览、搜索、依赖 DAG 与后台 check 诊断

## 适用场景

- 团队用 Claude Code/Codex/Cursor 做 AI 辅助开发时保持变更可评审可追踪
- 存量仓库不重写而增量引入规范与决策治理
- 用可执行守卫把"完成"定义为通过验证而非 agent 停止输出
- 在仓库内维护规格、决策与工作跟踪而非散落在聊天记录

## 场景标签

 · 领域:开发者工具/软件工程治理

## 证据(README 行号)

> L17: `govctl` is a governance-as-code CLI for teams using AI to build software seriously.
> L129: Check that the target agent runtime is ready, then install the bundled
> L291: - Teams using Claude Code, Codex, Cursor, or similar agents for real product work

## 星数曲线

```mermaid
xychart-beta
    title "govctl-org/govctl 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 275 --> 282
    line [276, 277, 278, 279, 280, 281, 281]
```

2026-11-07 276 → 2026-12-07 281（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3bbd11fe2c88` · [字段定义](../../DATASET.md)*
