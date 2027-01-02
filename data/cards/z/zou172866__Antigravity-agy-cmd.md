# zou172866/Antigravity-agy-cmd

⭐ 105 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**为 Antigravity 桌面端/IDE 提供工程规则注入与多智能体路由的插件**

面向 Google Antigravity 桌面端/IDE 的 Node.js 20+ 插件，通过单一 SessionStart 钩子注入工程规则并提供右侧 Sidecar 面板管理 7 个默认关闭的可选开关：修复前复现、防膨胀守卫、先确认需求、自动 git worktree 隔离、外部跨模型协作评审、计划批准后派工轻量模型、最终回复通俗化。更新走 Ed25519 签名与 SHA-256 校验，失败时原子回滚；提供 PowerShell/Shell 一行安装脚本与离线 ZIP 包，面板内或 CLI 均可升级。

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

- 7 个默认关闭的工程开关，在 Sidecar 面板实时切换，全关时零 token 开销
- 外部跨模型协作评审，支持 codex/auto/orca/custom 通道并兼容旧 claude 配置
- Ed25519+SHA-256 签名校验的自更新，含原子回滚
- 单一 SessionStart 钩子，无逐工具热路径钩子与 transcript 扫描

## 适用场景

- 给 Antigravity 内置智能体加一套可开关的工程约束规则
- 在批准计划后将轻量执行任务路由给内置轻量模型
- 需要隔离 worktree 并留存验证证据后再合并的代码修改流程
- 接入 Codex 等外部编码智能体做只读评审与协作调试

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Minimalist engineering-rule & auto-router plugin for Google Antigravity Desktop / IDE (v5 · pure Node.js 20+)**
> L17: - **7 opt-in engineering switches**: all default-off, toggled live in the right-hand Sidecar panel (`sidecar://agy-
> L47: 5. **External Cross-Model Collaboration & Review**: read-only draft review, isolated pre-fix reproduction and post-

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 108
    line [82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 100, 102, 106, 105, 105]
```

2026-12-04 82 → 2027-01-02 105（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fe429da19b7d` · [字段定义](../../DATASET.md)*
