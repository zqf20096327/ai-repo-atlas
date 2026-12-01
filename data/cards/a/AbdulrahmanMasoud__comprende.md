# AbdulrahmanMasoud/comprende

⭐ 66 · JavaScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/AbdulrahmanMasoud/comprende) · [官网](https://abdulrahmanmasoud.github.io/comprende/) · 个人维护

**让 AI 生成代码附带讲解并在合并前检验开发者理解度的插件**

面向 Claude Code、Cursor、Codex、Antigravity 的插件，做两件事：agent 写代码时用用户语言讲解新增 API、非显然逻辑与风险；可选的“所有权检查”按仓库开启，推送前 agent 就改动提问 1-6 题、由开发者自己写 PR 摘要，未通过则 git hook 阻止 push、CI 拒绝 PR。已掌握内容记录在本机 ~/.comprende/。通过各工具的插件市场或 git clone 安装，需 Node.js 20+；Windows 上为实验性支持，Antigravity 的 Windows hooks 尚不生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 按用户语言讲解新 API、非显然逻辑与风险
- 所有权检查：提问 1-6 题 + 开发者自写 PR 摘要，未通过则阻止 push/合并
- 三层保障：agent 拦截、git hook、CI 检查
- 支持 Claude Code、Cursor、Codex、Antigravity 四个工具

## 适用场景

- 团队开启所有权门禁，要求成员理解 AI 代码后才能合并
- 个人使用时让 AI 解释它写的非显然逻辑
- 团队负责人在 PR 上查看开发者对改动概念的讲解报告

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Comprende is a plugin for Claude Code, Cursor, Codex and Antigravity. It does two things:
> L9: 1. **The agent explains the code it writes**, briefly and in your language, but only the parts worth explaining: new
> L10: 2. **The ownership check** (optional, per repo). Before your code is pushed, the agent asks you a few questions abo

## 星数曲线

```mermaid
xychart-beta
    title "AbdulrahmanMasoud/comprende 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-30", "2026-12-01"]
    y-axis "stars" 0 --> 72
    line [4, 5, 44, 63, 64, 65, 66, 65, 66, 66]
```

2026-10-27 4 → 2026-12-01 66（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `387ae9d785c4` · [字段定义](../../DATASET.md)*
