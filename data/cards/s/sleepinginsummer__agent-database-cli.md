# sleepinginsummer/agent-database-cli

⭐ 37 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/sleepinginsummer/agent-database-cli) · [官网](https://www.npmjs.com/package/agent-database-cli) · 个人维护 · 中文 README

**给 Agent 提供多数据库 CLI 命令：安全执行查询与元信息读取**

用 Rust 封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的本地 CLI，将连接管理、SQL/Redis/MongoDB 命令执行、元信息读取和连接复用（daemon）暴露为 Agent 可调用的命令。默认启用只读模式并提供命令黑名单拦截高危操作；密码明文被动加密为本地密文引用；支持 SSH 隧道、分组/标签筛选和本地网页编辑配置。通过 npm 分发平台二进制子包，需 Node.js >= 20；Oracle 默认走 SQLcl（需自行安装，依赖 Java21）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读模式加命令黑名单双层拦截，黑名单优先于只读检查
- 密码/token/secret 被动加密存储，不保存或输出脱敏前明文
- 本地 daemon 连接复用与查询超时控制（keepAliveSeconds/环境变量）
- 本地编辑页面：分组/标签筛选、行级 diff、测试连接

## 适用场景

- 让 Claude Code/Codex 等 Agent 安全查询生产数据库
- 只读日常查询，写入前先由 AI 给 SQL 再人工确认执行
- 通过 SSH 隧道访问内网或 Redis 集群数据库
- 用网页编辑器可视化维护多数据库连接配置

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: 基于 CLI 的多数据库操作工具，将常见数据库连接、查询、元信息读取和连接复用能力封装为 Agent 可调用的本地命令。
> L20: `agent-database-cli` 是一个面向 Agent 的本地多数据库 CLI 工具，用 Rust 封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的连接、查询、元信息读取、只读控制、命
> L58: 安装请阅读 https://github.com/sleepinginsummer/agent-database-cli/blob/main/AI_INSTALL.md，按说明安装 CLI 并添加 `SKILL.md`。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-database-cli 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-21"]
    y-axis "stars" 35 --> 38
    line [37, 36, 37, 37]
```

2026-11-22 37 → 2026-12-21 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6cbd8d572b9c` · [字段定义](../../DATASET.md)*
