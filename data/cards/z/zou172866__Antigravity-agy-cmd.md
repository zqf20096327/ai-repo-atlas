# zou172866/Antigravity-agy-cmd

⭐ 105 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Antigravity 桌面端/IDE 的工程规则与自动路由插件**

面向 Google Antigravity Desktop/IDE 的插件，纯 Node.js 20+ 实现，通过单一 SessionStart 钩子按任务注入内置工程指令并做多智能体路由。提供右侧 Sidecar 面板中实时切换的 6 个默认关闭的工程开关，覆盖修复前复现、防膨胀守卫、外部跨模型审查、计划批准后轻量模型执行等。更新走 Ed25519+SHA-256 签名校验并支持原子回滚；v5 移除逐工具钩子与 transcript 扫描，开关全关时无 token 开销。面向使用 Antigravity 的开发者。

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

- 单一 SessionStart 钩子，开关全关时零 token 开销
- 6 个默认关闭的工程开关，右侧面板实时切换
- Ed25519+SHA-256 签名校验的自更新与原子回滚
- 外部跨模型审查支持 auto/codex/claude/orca/custom

## 适用场景

- 在 Antigravity 中按任务自动注入工程规则
- 计划批准后派工轻量模型执行、主会话校验
- 对计划与编辑结果做只读跨模型审查
- 需要签名校验与回滚的安装/更新流程

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Minimalist engineering-rule & auto-router plugin for Google Antigravity Desktop / IDE (v5 · pure Node.js 20+)**
> L17: - **6 opt-in engineering switches**: all default-off, toggled live in the right-hand Sidecar panel (`sidecar://agy-

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 76 --> 108
    line [78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 99, 98, 100, 102, 106, 105]
```

2026-12-03 78 → 2027-01-01 105（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d41be73151b1` · [字段定义](../../DATASET.md)*
