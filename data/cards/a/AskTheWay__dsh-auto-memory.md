# AskTheWay/dsh-auto-memory

⭐ 137 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/AskTheWay/dsh-auto-memory) · 个人维护

**为 DeepSeek Harness 提供持久化记忆的 dsh 插件**

面向 DeepSeek Harness（dsh）的开源插件，为默认不带记忆子系统的 agent harness 提供持久化记忆：记忆以普通 Markdown 文件存储在 $DSH_HOME/memory/ 下，通过 system-prompt 注入索引，提供 memory_write/read/list/search/delete 等工具调用。核心机制为四态信任机（candidate/verified/disputed/superseded）、逐字证据引用、注入审计日志与健康看板；无服务器、无嵌入模型依赖。仅在 dsh 特定版本（CLI/Desktop/Web profile）上经过验证，单条记忆体有 2000 UTF-16 码元上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四态信任机：candidate/verified/disputed/superseded，附逐字证据引用
- 记忆为可手工编辑、grep、git 管理的纯 Markdown 文件，零服务器零嵌入
- 每次注入均有日志，含 recall funnel 与健康看板
- 支持从 Claude Code 双向导入/导出记忆，并可导出为 AGENTS.md

## 适用场景

- 让 dsh agent 跨会话记住用户身份、偏好与项目上下文
- 审计 agent 记忆的来源证据与信任状态
- 把 Claude Code 中积累的记忆迁移到 dsh 并可反向导出

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: > DeepSeek Harness — native,
> L66: DeepSeek Harness is the hottest open agent harness on GitHub right now —
> L85: Memories are ordinary files under `$DSH_HOME/memory/` — hand-editable,

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-auto-memory 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 136 --> 148
    line [137, 138, 137, 139, 140, 142, 144, 145, 146, 147, 140, 142, 137, 137]
```

2026-11-25 137 → 2026-12-24 137（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fd5acc06b983` · [字段定义](../../DATASET.md)*
