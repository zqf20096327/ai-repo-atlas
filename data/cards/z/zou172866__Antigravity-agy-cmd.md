# zou172866/Antigravity-agy-cmd

⭐ 105 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**为 Google Antigravity IDE 提供工程规则与智能体自动路由的插件**

面向 Google Antigravity 桌面端/IDE 的 Node.js 20+ 插件：通过单一 SessionStart hook 注入 6 个默认关闭、可在右侧 Sidecar 面板实时切换的工程开关，包括修复前复现、防膨胀守卫、先确认需求、外部跨模型评审（auto/codex/claude/orca/custom）、计划批准后派发轻量模型执行、以及最终回复通俗化。提供 PowerShell/bash 一行式安装脚本与带 SHA-256 校验的离线 ZIP，自更新强制 Ed25519 签名与摘要验证并支持原子回滚。v5 移除了 per-tool 钩子与 transcript 扫描，不做 per-tool 硬阻断或 Stop 自动重试。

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

- 6 个默认关闭的工程开关，可在 Sidecar 面板实时切换
- 跨模型评审支持 auto/codex/claude/orca/custom 选项
- Ed25519 签名与 SHA-256 摘要验证的自更新与原子回滚
- 单一 SessionStart hook，开关全关时零 token 开销

## 适用场景

- 让 Antigravity 智能体在改代码前先复现问题、确认需求
- 计划批准后用轻量模型执行、主会话做验证
- 对草稿计划引入外部模型评审

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Minimalist engineering-rule & auto-router plugin for Google Antigravity Desktop / IDE (v5 · pure Node.js 20+)**
> L17: - **6 opt-in engineering switches**: all default-off, toggled live in the right-hand Sidecar panel (`sidecar://agy-
> L46: 4. **External Cross-Model Review**. Request feedback on the draft plan and during verification. Reviewers can run i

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8fb23eb892e7` · [字段定义](../../DATASET.md)*
