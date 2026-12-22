# yonatangross/orchestkit

⭐ 324 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编程 agent 提供 35 技能、30 agent 与 9 钩子的插件**

以 Claude Code 插件形式发布的开源（MIT）技能与 agent 集合：35 个按需加载的技能（FastAPI、React 19、测试、安全、数据库设计等）、30 个专职 agent 角色（后端架构师、安全审计员等）和 9 个仅做危害防护的钩子（密钥拦截、破坏性命令拦截、输出脱敏等）。同一插件打包适配 Cursor、Codex、Devin 等多个编程 agent 宿主，但钩子目前仅在 Claude Code 可用；另有 skills.sh 起步集通过 npx 安装。依赖用户自行配置 Context7 MCP 服务器，钩子无网络调用、不发遥测。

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

- 35 个技能按需加载、30 个专职 agent、9 个仅做危害防护的钩子
- 同一插件跨 Claude Code、Cursor、Codex、Devin 等 8 个宿主，附实测支持矩阵
- 钩子为纯本地运行：无网络调用、无模型调用、无遥测
- ork:setup 向导扫描仓库、推荐技能并写入 MCP 配置

## 适用场景

- 让编程 agent 记住项目的栈与规范，避免每次会话重复解释
- 在提交前自动拦截密钥写入、破坏性命令等危险操作
- 用 /ork:review-pr 等技能走查 PR 与提交流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L106: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design, loaded on-demand with zero overh
> L108: |** 9 Hooks**|Harm prevention only: secrets, destructive commands, fetched code, output redaction. No nudges, no i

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `374269738a4f` · [字段定义](../../DATASET.md)*
