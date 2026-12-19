# govctl-org/govctl

⭐ 283 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/govctl-org/govctl) · [官网](https://govctl-org.github.io/govctl/) · 组织维护

**面向 AI 编码的治理即代码 CLI：把提示与补丁转为 RFC/ADR/工作项**

Rust 编写的治理即代码 CLI，在仓库内建立 gov/ 目录下的 TOML 控制面（可 diff、可 PR 评审、schema 校验）。提供 RFC 条款与 spec→impl→test→stable 门控阶段、ADR 记录、工作项追踪、可执行的验证守卫、符合性案例映射，以及 FTS5 全文搜索、依赖排序、可恢复循环、跨项目引用、Git worktree 并行工作区和只读 TUI。通过为 Claude Code 或 Codex 安装技能、reviewer agent 与 hooks 实现集成，提供 /discuss、/gov 等斜杠命令。通过 cargo 安装，支持 self-update。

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

- gov/ TOML 控制面可 diff、可 PR 评审、schema 校验
- RFC 条款带 spec→impl→test→stable 门控阶段
- 可执行验证守卫与带审计的豁免机制
- 为 Claude Code/Codex 安装 skills、reviewer agents 与 hooks

## 适用场景

- 在现有仓库中渐进式引入 AI 编码治理（/migrate）
- 将 AI 生成的补丁纳入带验收标准的工作项与完成门控
- 用符合性案例把 RFC 条款链接到项目场景并追踪

## 场景标签

 · 领域:开发工具/软件工程流程

## 证据(README 行号)

> L12:  A governance harness for AI coding.
> L17: `govctl` is a governance-as-code CLI that puts an AI-operable control plane directly in your repository (`gov/` TOM
> L38: Install bundled skills, reviewer agents, and hooks for Claude Code or Codex:

## 星数曲线

```mermaid
xychart-beta
    title "govctl-org/govctl 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 277 --> 284
    line [278, 279, 280, 281, 282, 283, 283]
```

2026-11-20 278 → 2026-12-19 283（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e4a007ceccde` · [字段定义](../../DATASET.md)*
