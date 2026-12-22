# hanlulong/overleaf-sync-now

⭐ 21 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/hanlulong/overleaf-sync-now) · [官网](https://openecon.ai/) · 个人维护

**防止 Claude Code/Codex CLI 用过期本地副本覆盖 Overleaf 网页编辑**

面向 Overleaf+Dropbox 双端写作的 LaTeX 用户：Overleaf 网页改动每 10–20 分钟才同步到本地 Dropbox，AI agent 读到过期 .tex 并保存会静默覆盖网页新编辑。本工具以 agent skill、CLI 与 PreToolUse hook 三种形态介入，在 agent 每次读取或写入 Apps/Overleaf/ 下的 .tex/.bib/.cls/.sty/.bst 文件前探测 Overleaf 版本历史并拉取新增内容；提供自动项目映射、版本指纹缓存、冲突隔离备份、写操作 fail-closed 等数据安全机制。需 Overleaf 订阅、Dropbox 桌面端与 uv，支持 Claude Code 与 Codex CLI 的 hook 信任流程。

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

- PreToolUse hook 在每次 AI 读/写 .tex 等文件前探测并同步 Overleaf 最新内容
- 版本指纹缓存与 Dropbox-origin 回声过滤，未变更时仅 ~0.3–1 s 只读探测
- 写入 fail-closed：无法确定项目、拉到新内容或检测到冲突时阻断写入并告知 agent
- 覆盖前自动备份 30 天，冲突版本隔离保存并首次写入时阻断让用户裁决

## 适用场景

- 在 Overleaf 写论文并开启 Dropbox 同步，同时用 Claude Code 本地改稿
- 多设备编辑论文（网页+本地），避免 agent 覆盖网页新改动
- 与协作者共用 Overleaf 项目时保证本地 agent 工作在最新版本上

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L14: `overleaf-sync-now` is an **agent skill** (plus a CLI and PreToolUse hooks for Claude Code and Codex CLI) that clos
> L96: 1. The **PreToolUse hook** runs before every Claude Code `Read` / `Edit` / `Write` / `Bash` / `PowerShell` call and
> L105: 7. **Fail closed on writes** (since 0.5.0): the hook blocks a write (exit 2, with the reason shown to the agent) w

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/overleaf-sync-now 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `afb8fc53f758` · [字段定义](../../DATASET.md)*
