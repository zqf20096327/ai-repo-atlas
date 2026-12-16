# yonatangross/orchestkit

⭐ 321 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等 8 个编码代理提供技能、代理与钩子的开源插件包**

以 MIT 许可分发的插件集合，包含 35 个 skills、29 个 agents 和 10 个 hooks，为 Claude Code 提供完整插件形态，并打包适配 Cursor、Codex、Devin、OpenCode、Pi、Antigravity、Muse Code 等编码代理。Skills 覆盖工作流、FastAPI、React 19、测试、安全、数据库设计，按需加载；Hooks 仅做防护（密钥、破坏性命令、网络、输出脱敏），全部本地运行、无网络调用、无遥测。安装通过 claude plugin marketplace、Settings 插件市场或 npx skills（skills.sh）完成，README 还给出各宿主的实测支持矩阵。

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

- 35 个 skills、29 个 agents、10 个 hooks，随插件一并分发
- skills.sh 途径可给 Cursor/Codex/OpenCode 等宿主安装 skills 子集
- 10 个 hooks 全部为本地防护（密钥、破坏性命令、网络、脱敏），无网络调用与遥测
- README 提供按日期实测的宿主支持矩阵与证据文档路径

## 适用场景

- 让编码代理记住团队的 FastAPI、分页等工程约定，免去每次会话重复说明
- 在提交前自动运行测试并通过 /ork:review-pr 做代码审查
- 防止代理把密钥写入源码或执行破坏性命令
- 为多个编码代理宿主统一安装同一套技能包

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L106: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design, loaded on-demand with zero overh
> L171: OrchestKit registers 10 hooks, all harm prevention: one process runs the

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 303 --> 322
    line [304, 305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 321]
```

2026-11-17 304 → 2026-12-16 321（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ae9755fdfc90` · [字段定义](../../DATASET.md)*
