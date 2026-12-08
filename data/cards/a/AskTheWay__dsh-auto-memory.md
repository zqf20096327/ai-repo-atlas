# AskTheWay/dsh-auto-memory

⭐ 146 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AskTheWay/dsh-auto-memory) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 Claude Code 式持久记忆的插件**

面向 DeepSeek Harness（dsh）的记忆插件：将 agent 记忆存为本地 Markdown 文件，无需服务器与嵌入模型。核心机制是四态信任机（candidate/verified/disputed/superseded）、逐字证据引用与注入审计日志；记忆带 validUntil 过期时间，可经 Web UI 面板审阅、置顶与续期，支持工作区/用户作用域隔离与 Claude Code 双向导入导出。限制：仅依赖 dsh 的 profile/plugin 机制，运行需 Node 与 dsh 环境。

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

- 四态信任状态机 + 逐字证据链，未经用户验证的记忆不得标记 verified
- 记忆为 $DSH_HOME/memory/ 下的普通 Markdown 文件，可手编、grep、git 管理
- 每请求按字节预算注入记忆索引，全部注入记录留审计日志（recall funnel/健康面板）
- 支持从 Claude Code 导入记忆并可撤销，可信记忆可导出为 AGENTS.md

## 适用场景

- 让 dsh agent 跨会话记住用户偏好与项目经验
- 管理 agent 记忆的可信度，避免错误记忆反复注入
- 从 Claude Code 迁移既有记忆库并保持可回退
- 多个项目工作区间隔离记忆、按需跨项目检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: dsh plugin --profile web add dsh-auto-memory
> L67: models, tools, sandboxes, everything is a plugin. But it ships with **no memory
> L80: |**Trust machine**: candidate / verified / disputed / superseded + verbatim evidence|✗|✓|

## 星数曲线

```mermaid
xychart-beta
    title "AskTheWay/dsh-auto-memory 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 122 --> 148
    line [124, 128, 129, 132, 133, 135, 136, 137, 138, 137, 139, 140, 142, 144, 145, 146, 146]
```

2026-11-08 124 → 2026-12-08 146（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c9352f6e13b1` · [字段定义](../../DATASET.md)*
