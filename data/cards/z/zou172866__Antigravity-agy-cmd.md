# zou172866/Antigravity-agy-cmd

⭐ 98 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zou172866/Antigravity-agy-cmd) · 个人维护 · 中文 README

**Google Antigravity 插件：自动路由任务与守护 agent 执行**

面向 Google Antigravity Desktop/IDE 的插件，按任务规模路由内置指令：小改动直通，3 文件以上先出计划等待批准，多模块任务启动 swarm/workflow。通过 Stop-hook 在测试失败时阻止提前停止并自动重试（上限可配），本地确定性 hook 拦截假绿测试、弱化断言、桩代码与零编辑完成等捷径；读-only Plan Mode 下阻止绕过计划，付费命令默认关闭。依赖 Antigravity Desktop 与 Node.js 20+，提供侧边面板控制、面板内自更新与回滚。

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

- Stop-hook 自动重试：测试失败阻止提前停止，直至通过或达重试上限
- 零配额 Anti-Shortcut Integrity Guard 拦截假绿测试与弱化断言
- 按任务规模路由：≥3 文件先计划，多模块/批量任务接 swarm 工作流
- 右侧 Auto-Router 面板实时控制，Ed25519/SHA-256 校验的自更新

## 适用场景

- 让编码 agent 修 bug 时不因测试失败提前宣布完成
- 防止 agent 用 || true 掩盖失败测试或削弱断言
- 大改动强制先出计划批准，防止 read-only 模式下绕过计划
- Pro/Ultra 订阅者在疑难排查任务上自动派发 Boost 子代理

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Guardrail & auto-router plugin for Google Antigravity Desktop / IDE: never stop on failing tests · fresh-perspecti
> L73: Coding agents still announce "all done" on red tests, mask failures with `|| true` or weakened assertions, skip app

## 星数曲线

```mermaid
xychart-beta
    title "zou172866/Antigravity-agy-cmd 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 51 --> 102
    line [55, 66, 72, 74, 75, 78, 82, 84, 86, 89, 90, 92, 95, 94, 96, 97, 98, 98]
```

2026-11-26 55 → 2026-12-22 98（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3836ef520e29` · [字段定义](../../DATASET.md)*
