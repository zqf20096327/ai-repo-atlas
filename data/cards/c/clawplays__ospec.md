# clawplays/ospec

⭐ 381 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/clawplays/ospec) · [官网](https://ospec.ai) · 个人维护

**为 AI 编码 CLI 提供规格驱动工作流的本地工作台**

Ospec 是本地优先、零 LLM API key 的 AI 工程工作台（CLI、桌面端、Web 端、移动端）：复用用户已登录的本地 AI 编码 CLI（Claude Code、OpenAI Codex、Antigravity/Gemini CLI 及可插拔外部 CLI），在隔离的 Git worktree 中并发运行最多 6 个 AI 对话，编排并行 DAG 波次，提供可视化 diff 审查与冲突解决、实时预览、4 层知识库与 4 级权限沙箱。数据存于本地 SQLite，桌面版打包 Electron。需 Node.js ≥18（Web 工作台 ≥22.5）。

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

- 复用本地已登录 AI 编码 CLI，无需 LLM API key，并发 6 个隔离 Git worktree 对话
- 2D DAG Canvas 与 Wave Auto-Pilot 并行任务编排，含手动门与自动重试
- 可视化 diff/合并冲突解决与 Layer-0 确定性规则检查、Layer-1 跨模型盲审
- 4 层渐进式知识库，可非破坏性迁移 CLAUDE.md、AGENTS.md、Cursor 规则等

## 适用场景

- 用已有的 Claude Code/Codex 订阅并行推进多个编码任务
- 以 spec 驱动方式管理多阶段目标与验收门
- 团队内统一 AI 编码任务的审查、验证与知识沉淀

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L29: **Ospec 4.0** (`@clawplays/ospec-cli`) is a local-first, zero-API-key **AI Engineering Workbench, CLI, Desktop Clie
> L63: ### 2. Zero-API-Key Local AI Engines, Pluggable CLIs & Live Quota

## 星数曲线

```mermaid
xychart-beta
    title "clawplays/ospec 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 380 --> 394
    line [391, 392, 393, 392, 393, 381, 381]
```

2026-11-18 391 → 2026-12-17 381（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cb241140d176` · [字段定义](../../DATASET.md)*
