# sleepinginsummer/agent-database-cli

⭐ 37 · Rust · MIT · 推送 2026-11-13 · [GitHub](https://github.com/sleepinginsummer/agent-database-cli) · [官网](https://www.npmjs.com/package/agent-database-cli) · 个人维护 · 中文 README

**给 AI Agent 提供多数据库查询操作的本地 CLI 工具**

用 Rust 封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的连接、SQL/命令执行、元信息读取与连接复用，封装为本地 CLI 命令供 Agent 调用。内置只读模式（默认开启）与命令黑名单两层权限控制，先查黑名单再查只读；密码等敏感信息在首次使用时加密写入本地 secrets.json，配置中以密文引用替代明文。提供 npm 全局安装、源码安装与 AI 一键安装（SKILL.md），并带本地 Web 编辑页面管理连接配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 MySQL/PostgreSQL/Redis/Oracle/MongoDB 五类数据库及 Redis 集群模式
- 默认只读模式加命令黑名单的两层权限控制，拦截高危命令
- 明文密码自动加密为本地密文引用，不保存或输出脱敏前的密码
- 本地 daemon 连接复用与查询超时控制，配套 Web 配置编辑页面

## 适用场景

- 让 AI Agent 以受控只读方式查询生产数据库
- AI 生成 SQL 后由人工确认再对专用写入连接执行
- 通过 SSH 隧道访问内网或云上数据库并管理连接配置

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: 基于 CLI 的多数据库操作工具，将常见数据库连接、查询、元信息读取和连接复用能力封装为 Agent 可调用的本地命令。
> L20: `agent-database-cli` 是一个面向 Agent 的本地多数据库 CLI 工具，用 Rust 封装 MySQL、PostgreSQL、Redis、Oracle、MongoDB 的连接、查询、元信息读取、只读控制、命
> L58: 安装请阅读 https://github.com/sleepinginsummer/agent-database-cli/blob/main/AI_INSTALL.md，按说明安装 CLI 并添加 `SKILL.md`。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-database-cli 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-25", "2026-12-04", "2026-12-07"]
    y-axis "stars" 34 --> 38
    line [35, 37, 36, 37, 37]
```

2026-11-07 35 → 2026-12-07 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `54896e254f65` · [字段定义](../../DATASET.md)*
