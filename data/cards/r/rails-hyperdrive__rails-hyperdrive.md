# rails-hyperdrive/rails-hyperdrive

⭐ 91 · Ruby · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rails-hyperdrive/rails-hyperdrive) · 组织维护

**开发态 Rails engine：为 AI 编码 agent 提供运行中的应用内省与技能分发**

以 Rails engine 形式挂在开发环境的 `/_hyperdrive` 路径上的 MCP 服务器，提供 8 个工具（执行 Ruby、只读 SQL、tail 日志、列出模型/路由、定位源码、查 RDoc、栈快照），让编码 agent 直接读取已启动应用的实时状态。另一侧是内容分发机制：`hyperdrive:init` 按 Gemfile.lock 匹配安装 companion gem 携带的 skills/guidelines/agents/commands 四类制品到 `.claude/` 目录；bundler 插件与 `hyperdrive:sync` 负责增量同步，冲突时提供 merge/sidecar/overwrite 策略。仅供 development 环境使用，本 gem 不自带内容。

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

- 8 个 MCP 工具直接从 booted Rails 进程读取：只读 SQL 限 SELECT/WITH/EXPLAIN 且 100 行上限
- 按 Gemfile.lock 匹配分发四类 agent 制品（skills/guidelines/agents/commands），只装匹配的
- bundler 插件在 bundle install 时自动增量安装 companion gem 内容
- sync 冲突处理提供 git 三方合并、sidecar 副本、overwrite 及可配置的 --resolve 命令管道

## 适用场景

- 让 Claude Code 之类的 agent 直接查询运行中 Rails 应用的路由、模型与实时 schema
- 按项目实际依赖自动为 agent 装入匹配版本的框架使用指南
- 依赖升级后用 merge/sidecar 流程合并 agent 制品的本地修改

## 场景标签

 · 领域:开发者工具/Rails 生态

## 证据(README 行号)

> L9: Rails Hyperdrive is a development-only Rails engine for working on Rails apps with AI coding agents. It gives the ag
> L11: - **Live introspection.** The engine mounts an MCP (Model Context Protocol) server at `http://localhost:3000/_hyper
> L56: - **Skills**: *lazy*. Loaded on demand via Claude Code's native description matcher. Procedural knowledge: "how to 

## 星数曲线

```mermaid
xychart-beta
    title "rails-hyperdrive/rails-hyperdrive 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 84 --> 92
    line [85, 86, 89, 90, 91, 91]
```

2026-11-26 85 → 2026-12-25 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `20b639b12b92` · [字段定义](../../DATASET.md)*
