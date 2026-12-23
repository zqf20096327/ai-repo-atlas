# sleepinginsummer/agent-database-cli

⭐ 37 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/sleepinginsummer/agent-database-cli) · [官网](https://www.npmjs.com/package/agent-database-cli) · 个人维护 · 中文 README

**给 AI Agent 提供多数据库本地命令行操作能力**

用 Rust 编写的面向 Agent 的本地多数据库 CLI，封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的连接、SQL/命令执行、元信息读取与连接复用（本地 daemon）。安全机制包括默认只读模式、命令黑名单、密码本地加密存储与 SSH 隧道；提供本地 Web 页面编辑配置。通过 npm 分发平台二进制子包，需 Node.js >= 20；Oracle 默认走 SQLcl（需 Java21），原生驱动需 Oracle Instant Client。通过 install-skill 安装 SKILL.md 供 Agent 调用。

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

- 封装 5 种数据库（MySQL/PostgreSQL/Redis/Oracle/MongoDB）为 Agent 可调用的 CLI 命令
- 默认只读模式与命令黑名单双重拦截，黑名单优先级更高
- 密码/私钥本地加密存储为 *Ref 引用，不输出脱敏前明文
- 本地 daemon 连接复用与查询超时控制，Redis keys 用 SCAN 分批读取

## 适用场景

- 让 Claude Code/Codex 等 Agent 安全查询生产数据库
- 为 Agent 配置只读连接和黑名单拦截高危 SQL
- 通过 SSH 隧道让 Agent 访问内网数据库
- 本地可视化编辑和管理多数据库连接配置

## 场景标签

 · 领域:开发者工具/数据库

## 证据(README 行号)

> L3: 基于 CLI 的多数据库操作工具，将常见数据库连接、查询、元信息读取和连接复用能力封装为 Agent 可调用的本地命令。
> L20: `agent-database-cli` 是一个面向 Agent 的本地多数据库 CLI 工具，用 Rust 封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的连接、查询、元信息读取、只读控制、命
> L58: 安装请阅读 https://github.com/sleepinginsummer/agent-database-cli/blob/main/AI_INSTALL.md，按说明安装 CLI 并添加 `SKILL.md`。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-database-cli 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-04", "2026-12-23"]
    y-axis "stars" 35 --> 38
    line [37, 36, 37, 37]
```

2026-11-24 37 → 2026-12-23 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e5fe53b058a5` · [字段定义](../../DATASET.md)*
