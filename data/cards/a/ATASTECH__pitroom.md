# ATASTECH/pitroom

⭐ 54 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ATASTECH/pitroom) · [官网](https://www.npmjs.com/package/pitroom) · 组织维护

**为贵价编码 agent 配免费工人的任务分发 CLI**

Pitroom 是一个 TypeScript CLI，把编码 agent 的读取、修复、测试与审查交给并行运行的廉价 worker CLI（OpenCode、Codex、Claude Code、Gemini CLI、Qwen Code、Kilo Code、Antigravity、Cursor CLI）执行，agent 只收到答案、精确 diff 与回执。机制包括引用 path:line 的磁盘核验、git guard 阻止 commit/push/reset、isolate 隔离副本、fallback 工人链、最多 20 个并行 worker、本地 dashboard 与历史/统计。不硬编码模型，使用 worker CLI 的默认模型，记录存于 ~/.local/state。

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

- 支持 8 种 worker CLI，可混用并跨 CLI 设 fallback 链
- 引用的 path:line 在磁盘核验，agent 免于重读文件
- git guard 与权限地板：无 commit/push/reset、无 sudo、拒绝删文件补丁
- 本地 dashboard 展示运行、diff、历史与统计，零运行时依赖

## 适用场景

- 让主 agent 把代码阅读与审查委派给免费模型 worker 并行执行
- 统计并展示主模型节省的 token 开销（savings 卡片）
- 在脏工作树中精确应用/回滚 worker 的隔离补丁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Model-agnostic · Verified answers · Receipts, not vibes · OpenCode / Codex / Claude Code / Gemini CLI / Qwen Code / 
> L40: > **Your agent stays in the driver's seat. A pit crew of cheap workers does the legwork in parallel, while your age
> L50: OpenCode, Codex CLI, Claude Code, Gemini CLI, Qwen Code, Kilo Code, Antigravity CLI and Cursor CLI (the last two be

## 星数曲线

```mermaid
xychart-beta
    title "ATASTECH/pitroom 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-06", "2026-12-23"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-24 53 → 2026-12-23 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `929cbf7ad5c3` · [字段定义](../../DATASET.md)*
