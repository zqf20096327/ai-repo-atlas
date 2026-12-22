# genged/capshelf

⭐ 22 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/genged/capshelf) · 个人维护

**跨仓库共享与版本锁定 Claude Code 技能配置的 CLI**

把编码代理的技能、子代理、设置与 MCP 服务器集中存放在一个用户自有的 Git 数据仓库中，各项目按条目锁定版本；本地修改通过 promote 提回数据仓库（默认开 PR），其他项目在显式运行 update 前保持原版本。提供 drift 检测、三方合并、before-push 确认、CI 漂移检查（status --strict）、技能校验（validate）、本地 Web 仪表盘（capshelf ui），并安装一个让代理代为执行命令的 capshelf 技能。支持 Claude Code、Codex CLI、Cowork/claude.ai 与 Pi 的配置目录。无账号、无托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每项目独立 pin 版本，update 前其他项目不受影响
- promote 默认经 PR 审阅，推送前请求确认；--strict 使 CI 在漂移时退出码 4
- status 报告条目状态并读取 Claude Code 已有 transcripts 统计技能调用频次
- 从任意 Git 仓库 URL 试装技能，安装前列出仓库、commit、文件与许可发现

## 适用场景

- 在多个仓库复用同一套代理技能并按项目锁版本
- 团队像审代码一样在 PR 中审阅代理配置变更
- CI 中检测项目代理配置是否落后于共享版本
- 用本地 Web 仪表盘查看各机器项目的漂移与覆盖情况

## 场景标签

 · 领域:开发者工具/编码代理配置管理

## 证据(README 行号)

> L5:  A command-line tool for Claude Code, Codex CLI, and Pi.
> L15: Capshelf keeps your coding-agent config in one Git repo that you own. Each
> L33: Capshelf is for a developer who keeps the same skills in many repos. It is

## 星数曲线

```mermaid
xychart-beta
    title "genged/capshelf 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd05c9d290d7` · [字段定义](../../DATASET.md)*
