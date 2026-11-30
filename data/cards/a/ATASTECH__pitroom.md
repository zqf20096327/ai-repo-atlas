# ATASTECH/pitroom

⭐ 53 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/ATASTECH/pitroom) · [官网](https://www.npmjs.com/package/pitroom) · 组织维护

**为编码 agent 分派廉价并行 worker 的开发工作流工具**

Pitroom 以 CLI 形式运行：主 agent 保留决策权，把阅读、修复、测试、审查等任务分派给多个廉价 worker CLI 并行执行，worker 只回传答案、精确 diff 和收据（tokens、压缩比、成本估算）。worker 引用的 path:line 会在磁盘上核验；内置 git guard 禁止 commit/push/reset 等操作，支持 isolate 模式私有副本运行后以补丁交付。提供 fallback worker 链、dashboard 历史与统计页、14 个 Agent Skills 及 Claude Code/Codex 插件，模型不硬编码，使用 worker CLI 默认模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 worker 并行（默认最多 20 个）与跨 CLI 混合、fallback 链自动降级
- worker 引用的 path:line 在磁盘核验后才被主 agent 采信
- git guard 与权限地板：禁止改历史、sudo、发布、读密钥文件
- 仪表盘展示运行、历史、统计，零运行时依赖的 TypeScript CLI

## 适用场景

- 让主编码 agent 把大量代码阅读和审查外包给免费/廉价模型并行完成
- 混合使用多个 worker CLI 并为限速模型配置 fallback 链
- 在后台跑隔离补丁任务，事后审查并精确 apply/revert

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: > **Your agent stays in the driver's seat. A pit crew of cheap workers does the legwork in parallel, while your age
> L50: OpenCode, Codex CLI, Claude Code, Gemini CLI, Qwen Code, Kilo Code, Antigravity CLI and Cursor CLI (the last two be
> L79: - **Works with any agent.** Fourteen Agent Skills: the superpowers development workflow run by workers, plus delega

## 星数曲线

```mermaid
xychart-beta
    title "ATASTECH/pitroom 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-30"]
    y-axis "stars" 26 --> 55
    line [29, 51, 28, 52, 53, 53]
```

2026-10-28 29 → 2026-11-30 53（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8c603fae6c12` · [字段定义](../../DATASET.md)*
