# buildkite/skills

⭐ 22 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/buildkite/skills) · 组织维护

**给 AI 编码代理装上 Buildkite CI 技能的官方技能集**

Buildkite 官方为 Claude Code、Cursor、Kiro 等 AI 编码代理提供的技能包：安装后代理可生成 pipeline YAML、运行 bk 与 buildkite-agent CLI、调用 REST/GraphQL API、配置 agent 并运行 preflight 构建。包含 8 个工作流（pipelines、migration、build failures、preflight、agent-runtime、cache、CLI、API），以 SKILL.md 形式遵循开放的 Agent Skills 标准，通过 npx、Claude 插件市场、Cursor 市场或手动复制目录安装。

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

- 8 个工作流技能：pipelines、迁移、构建失败诊断、preflight、agent-runtime、cache、CLI、API
- 支持 Claude Code 插件市场、Cursor 市场、Kiro powers 与手动复制多种安装方式
- 技能遵循开放 Agent Skills 标准（SKILL.md + references/ 按需加载）
- 含 `bk pipeline convert` 从 GitHub Actions/Jenkins/CircleCI 等迁移的规划技能

## 适用场景

- 让编码代理直接生成与修改 Buildkite pipeline 配置
- 用代理诊断失败、卡住的 CI 构建并分析日志
- 将现有 CI 配置从 GitHub Actions/Jenkins 等迁移到 Buildkite

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: The official Buildkite skills for Claude Code, Cursor, and other AI coding
> L4: agents. Install them into your agent of choice so it can generate correct
> L5: pipeline YAML, run `bk` and `buildkite-agent` CLI commands, call the API,

## 星数曲线

```mermaid
xychart-beta
    title "buildkite/skills 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-20"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-21 19 → 2026-12-20 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1e0175161a8f` · [字段定义](../../DATASET.md)*
