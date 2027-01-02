# yonatangross/orchestkit

⭐ 331 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等 AI 编码代理提供技能、代理与钩子的插件集**

OrchestKit 是一个 MIT 许可的开源插件包（ork），为 Claude Code 提供 35 个技能（FastAPI、React 19、测试、安全、数据库设计等工作流）与 30 个专业代理（backend-architect、security-auditor 等），并通过 skills.sh/npm、插件市场等途径打包给 Cursor、Codex、Devin、OpenCode 等共 8 个编码代理。提供 /ork:setup 引导向导、/ork:auto 任务路由；自 13.0.0 起不注册任何钩子，权限依赖宿主的规则与沙箱，声明不含遥测。Context7 MCP 服务器是 25 个代理的前置条件，但由用户自行配置。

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

- 35 个技能与 30 个专业代理，按宿主支持矩阵分发到 8 个编码代理
- /ork:setup 向导扫描仓库、推荐技能并写入 MCP 配置
- 自 13.0.0 起不注册钩子，无遥测，权限交由宿主管理
- 提供 ork-alpha 跟踪 main 分支与 ork-mech 无值守 Codex profile

## 适用场景

- 让 Claude Code 会话持久携带团队工程模式与规范
- 为 Cursor/Codex/OpenCode 安装同一套技能目录
- 用 /ork:auto 按目标自动路由到合适技能
- 用 ork-mech profile 执行重命名、升级等机械性无人值守任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L43: |Claude Code|35|30|plugin (CLI)|Claude Code 2.1.350 or newer|
> L107: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design. Each session carries the names a

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 312 --> 332
    line [313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 325, 327, 329, 331, 331]
```

2026-12-04 313 → 2027-01-02 331（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `db18702b9df5` · [字段定义](../../DATASET.md)*
