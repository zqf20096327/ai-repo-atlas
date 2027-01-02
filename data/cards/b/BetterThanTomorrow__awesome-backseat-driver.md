# BetterThanTomorrow/awesome-backseat-driver

⭐ 13 · Clojure · MIT · 推送 2026-11-29 · [GitHub](https://github.com/BetterThanTomorrow/awesome-backseat-driver) · 个人维护

**为 Clojure REPL 优先开发提供 AI agent 插件的市场仓库**

该仓库是一个插件市场（marketplace），面向在 VS Code Copilot、Cursor 与 Claude Code 中进行 Clojure 开发的用户，收录 agents、skills 与 workflows 内容，配合 Calva Backseat Driver 实现 REPL 优先的交互式编程。插件包含 agent 与 skill 两类内容，由 agent 惰性加载以控制上下文占用。仓库以 Copilot 清单为源文件，通过 babashka 脚本生成 Cursor 与 Claude Code 清单，并提供 validate/publish 命令做结构校验与发布。仓库自述尚处早期（WIP）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 收录约 10 个插件与 1 条 instruction，覆盖 babashka、shadow-cljs、squint 等 Clojure 生态
- 插件内容由 agent 惰性加载，仅添加加载提示描述
- 以 Copilot 清单为源，用 bb 脚本生成 Cursor 与 Claude Code 清单
- 提供 bb validate 校验三种平台插件结构，CI 运行

## 适用场景

- 在 Copilot/Cursor/Claude Code 中安装 Clojure 开发相关 agent 与 skill
- 为 ClojureScript 项目（squint/shadow-cljs）配置 REPL 工作流
- 维护自己的插件并发布到该市场

## 场景标签

`编码 Agent` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L3: *Plugin marketplace for Clojure AI context in VS Code Copilot, Cursor, and Claude Code*: agents, skills, and workflo
> L10: ## Plugins

## 星数曲线

```mermaid
xychart-beta
    title "BetterThanTomorrow/awesome-backseat-driver 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `befb051bc3ad` · [字段定义](../../DATASET.md)*
