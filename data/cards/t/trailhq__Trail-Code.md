# trailhq/Trail-Code

⭐ 11,897 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/trailhq/Trail-Code) · [官网](https://trailhq.com/trail-code) · 组织维护

**给 Claude Code/Codex 多会话用户的统一决策收件箱**

以 npm 包形式安装的 Claude Code/Codex 插件：用 /inbox 汇总多个编码会话中等待人工决定的问题、权限请求与计划，用户在单一界面作答后会话继续执行。支持将共享会话链接发给队友，在浏览器中只读查看或按权限介入；通过仓库内 .md 笔记保存已定决策，agent 提问前先查规则与笔记。不可撤销操作由 hook 强制人工确认；代码与收件箱留在本地，共享会话经加密中继传输，遥测可关闭。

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

- /inbox 汇总多会话待决事项并就地作答
- 浏览器打开的共享会话，支持建议/完全访问两档权限
- 决策笔记（.md）落库，agent 提问前先检索既往答案
- 不可撤销操作由 hook 强制人工批准，无静默放行

## 适用场景

- 同时开多个 Claude Code 会话时统一处理等待项
- 队友远程介入我的 agent 会话帮忙决策
- 团队沉淀重复决策，避免 agent 反复询问同一问题

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L5: Trail-code is a decision inbox for Claude Code and Codex. Type `/inbox` to see which sessions are waiting on you and
> L70: It lives inside Claude Code or Codex, so there's no new app, no account and no API key. For Codex, use `--agents ag
> L160: Like every plugin, Trail-code runs with your permissions.

## 星数曲线

```mermaid
xychart-beta
    title "trailhq/Trail-Code 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 11516 --> 11931
    line [11550, 11565, 11577, 11586, 11626, 11644, 11669, 11684, 11745, 11760, 11771, 11780, 11786, 11799, 11804, 11822, 11836, 11840, 11850, 11858, 11864, 11868, 11876, 11883, 11886, 11890, 11897]
```

2026-12-01 11,550 → 2026-12-30 11,897（+347）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1f1e528c1ef3` · [字段定义](../../DATASET.md)*
