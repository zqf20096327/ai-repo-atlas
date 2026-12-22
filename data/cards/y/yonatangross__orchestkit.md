# yonatangross/orchestkit

⭐ 324 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**给 Claude Code 等 coding agent 提供 35 技能/30 agent/9 钩子的开源插件**

以 MIT 许可发布的 Claude Code 插件，打包为 skills、agents 与 hooks 三类组件：skills 覆盖 FastAPI、React 19、测试、安全、数据库设计等开发流程并按需加载；agents 为按任务路由的专职角色；hooks 仅做防护（密钥写入、破坏性命令、网络获取代码、输出脱敏），不注入上下文、不发网络请求。除 Claude Code 完整插件外，还通过插件市场、skills.sh 等方式分发到 Cursor、Codex、Devin、OpenCode 等多个宿主，各宿主的 skills/agents/hooks 支持程度以实测矩阵列出。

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

- 35 skills 按需加载，覆盖 FastAPI/React 19/测试/安全等开发场景
- 9 个防护型 hooks：密钥守卫、破坏性命令拦截、输出脱敏
- README 提供按日期实测的多宿主支持矩阵（Claude Code/Cursor/Codex/Devin 等）
- hooks 仅写本地文件，无网络调用与遥测

## 适用场景

- 给 Claude Code 配置持久化的团队编码模式与工作流技能
- 在编码 agent 中自动拦截密钥泄露与破坏性命令
- 让 PR 审查、提交、部署等环节走固定的技能流程

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L104: |Component|Details|
> L171: OrchestKit registers 9 hooks, all harm prevention: one process runs the

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 304 --> 325
    line [305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 324]
```

2026-11-23 305 → 2026-12-22 324（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3dc7d7c8b6a0` · [字段定义](../../DATASET.md)*
