# smc2315/harness-memory

⭐ 22 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/smc2315/harness-memory) · 个人维护

**为 Claude Code 提供触发式项目记忆层，在工具执行前拦截已知错误**

以 Claude Code hooks 形式安装的项目记忆工具：从用户纠正与失败命令等会话事件中提取结构化记忆（类型、作用域 glob、触发签名、置信度、来源），并在 PreToolUse 边界按 advise/confirm/soft_deny/deny 四级 enforcement 生效。数据存于项目内 SQLite（sql.js WASM 实现，无原生依赖），热路径读取预生成 JSON 快照，每次工具调用不产生 LLM 调用；自动学习的记忆带 TTL 与较低信任权重，人工记忆不可被自动路径降级。当前 0.6.0-rc.5 仅支持 Claude Code，Codex 与 OpenCode 支持在后续版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个生命周期触发点（session_start/before_model/before_tool/after_tool），重点在工具执行前拦截
- 记忆写入路径：episode→extraction→validation→deterministic reconcile，人工记忆不可被自动降级
- SQLite 存储（sql.js WASM），无原生依赖、无守护进程、无每次工具调用的 LLM 请求
- 提供 hm install/doctor/import/review/uninstall 等 CLI 命令

## 适用场景

- 让 Claude Code 记住项目特定的命令与规范（如用 pnpm 而非 npm test）
- 在工具执行前阻止 agent 重复已知错误
- 把 CLAUDE.md、AGENTS.md 或 Claude Code 自动记忆中的条目转为可强制执行的规则

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Trigger-aware project memory for Claude Code.** harness-memory learns policies and pitfalls from your own sessions
> L25: 1. **Timing.** Knowledge has four lifecycle triggers — `session_start`, `before_model`, `before_tool`, `after_tool`
> L10: > **0.6.0-rc.5 — Claude Code only.** Codex hooks arrive in 0.6.1 and OpenCode (V2 plugin) in 0.6.2. v0.5 was an Ope

## 星数曲线

```mermaid
xychart-beta
    title "smc2315/harness-memory 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9f093b96beb5` · [字段定义](../../DATASET.md)*
