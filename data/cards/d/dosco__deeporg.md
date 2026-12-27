# dosco/deeporg

⭐ 3,267 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dosco/deeporg) · [官网](https://deeporg.io) · 组织维护

**让企业员工用自然语言查询和操作内部数据库/API/文件/代码的 AI agent**

面向企业部署的 AI agent：连接公司已有的数据库、数仓、API、文件和源码，用户用自然语言提问，agent 自动定位相关表并生成查询，由底层 GraphJin 引擎编译为单条数据库查询执行。查询执行前会校验访问规则，变更操作默认等待人工批准。通过脚本/npm/brew/Windows 安装包/Docker 部署，要求 SQLite 或 PostgreSQL 作为存储，可经 MCP 接入 Claude Code 等客户端。v4 不支持从 v3 自动迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动生成查询并经访问规则校验，无需逐个手写工具
- 变更类操作默认等待用户批准
- 提供基准测试与可评分的 agent 训练环境
- 通过 MCP 端点供 Claude Code 等客户端调用

## 适用场景

- 员工用自然语言查询公司数据库和数仓
- 统一接入数据库、API、文件等多类数据源做问答
- 在企业自有系统上评测或用强化学习训练 agent

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L11: DeepORG is an AI agent that answers questions and makes changes across the
> L71: you ask a question. DeepORG 4 requires a fresh SQLite or PostgreSQL store and the same

## 星数曲线

```mermaid
xychart-beta
    title "dosco/deeporg 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 3238 --> 3269
    line [3240, 3243, 3247, 3252, 3255, 3256, 3259, 3260, 3262, 3263, 3264, 3265, 3266, 3267, 3267]
```

2026-11-28 3,240 → 2026-12-27 3,267（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `43a3c4809539` · [字段定义](../../DATASET.md)*
