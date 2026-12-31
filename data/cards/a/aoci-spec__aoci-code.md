# aoci-spec/aoci-code

⭐ 3,440 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码 Agent 提供持久化代码库索引与长期上下文的 MCP 服务**

以 Go 编写的本地 MCP 服务与 CLI：由编码 Agent 为代码库每文件和数据库表各写一条索引条目（职责 F、需同读 R、调用契约 A、不可违背约束 S），存为 Git 版本化的纯文本文件，Agent 任务前一次性读取以获知全系统。MCP 服务检测代码变更并派发待更新条目，Agent 完成任务后增量维护。支持 MySQL/PostgreSQL/MongoDB 及 openGauss、SQLite 的表级索引；仅本地运行、只读源码与表结构、不联网、凭据以环境变量名引用不落盘。首次构建约每小时处理 20 万行代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git 版本化的纯文本代码索引，含 FRAS 四字段条目格式
- MCP 服务检测代码变更并派发条目更新，任务后增量维护
- 支持代码库与数据库结构（MySQL/PostgreSQL/MongoDB/openGauss/SQLite）双索引
- 仅本地运行：不联网、只读源码与表结构、不存储数据库凭据

## 适用场景

- 让 Agent 接手既有大型代码库而不需每次重新通读
- 项目换人或换 Agent/新会话时通过一次读索引恢复上下文
- 为含数据库的系统同时建立代码与表结构索引
- 非专业开发者持续迭代自己的系统

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se
> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L135: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3124 --> 3468
    line [3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3381, 3397, 3406, 3412, 3418, 3422, 3429, 3430, 3440]
```

2026-12-02 3,152 → 2026-12-31 3,440（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3c90b0adf739` · [字段定义](../../DATASET.md)*
