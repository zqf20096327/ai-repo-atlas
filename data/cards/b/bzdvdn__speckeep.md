# bzdvdn/speckeep

⭐ 54 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bzdvdn/speckeep) · [官网](https://bzdvdn.github.io/speckeep/) · 个人维护

**给 AI 编码代理的 Proof Cards 任务式开发流程工具**

基于纯文件的 coding agent 工作流管理工具：每个交付物一张任务卡（do.md 含目标/验收标准/任务/Proof 证据），通过 speckeep check、guard、archive 等命令做机器可验证的完成判定，并在 specs 目录旁保留可追溯的历史。为 19 个 agent 适配器（Claude Code、Codex、Cursor、aider 等）以 skills-first 方式铺设技能包，CLI 作为确定性门控主干。npm 提供启动器下载原生二进制，另支持 brew/scoop/go install/源码构建。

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

- 19 个 agent 适配器以 skills-first 方式安装技能包
- Proof: 证据行机制：已勾选任务无证据则 check/archive 阻断
- speckeep guard 作为 CI 门控，GitHub Action 开箱可用
- 支持从 OpenSpec/Spec Kit 导入迁移

## 适用场景

- 让 AI 编码代理跨会话保持需求与上下文一致
- 在 CI 中机器验证每个功能是否可关闭
- 在大型单仓中为 agent 维护模块级上下文文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Proof Cards: task-first development for coding agents.** One card per deliverable, checked evidence for every clo
> L46: - **19 agent adapters** — Claude Code, Codex, Cursor, Copilot, OpenCode, aider, Amazon Q, Gemini, Jules, Cline, Dev
> L93: Agent support is **skills-first**: `speckeep init --agents opencode,claude` lays the 2.0 skill pack (`do`, `package

## 星数曲线

```mermaid
xychart-beta
    title "bzdvdn/speckeep 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 39 --> 55
    line [40, 42, 43, 42, 54, 53, 54, 54]
```

2026-12-03 40 → 2026-12-24 54（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e93fcd0b5399` · [字段定义](../../DATASET.md)*
