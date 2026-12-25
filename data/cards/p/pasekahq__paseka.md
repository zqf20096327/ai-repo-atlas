# pasekahq/paseka

⭐ 13 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/pasekahq/paseka) · 个人维护

**个人 AI 助手的 agent 生态 Rust 工作区：自管 agent 循环**

一个 Rust cargo 工作区，构建围绕个人 AI 助手的基础设施：自有 agent 循环（paseka-engine，模型仅经 qb 模型网关调用）、Telegram 通道（paseka-channels）、主人收件箱（paseka-core）、归档存储守护进程（paseka-memory）等模块，模块间仅通过 JSON Schema/OpenAPI 契约在线通信。现有 Python hive 负责任务卡与调度，待 Rust 版替换。状态为 alpha/预发布，提供静态 x86_64 musl 二进制，作者声明面向能跟随 runbook 的测试者，非一般用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自有 agent 循环（paseka-engine），模型仅通过 qb 网关调用
- 语言中立契约：JSON Schema 2020-12 / OpenAPI 3.1 文件配合 golden fixtures
- 源连接器运行器：systemd 用户级瞬态服务、seccomp 限制、网络 broker 地址过滤
- paseka status 探测各守护进程并按退出码报告状态

## 适用场景

- 自托管一套以 Telegram 为主通道的个人助手系统
- 以契约驱动的方式组合多语言组件构建 agent 基础设施
- 按计划调度并沙箱化运行源连接器同步任务

## 场景标签

`模型网关` `AI 助手` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7: `paseka` is the home of a personal agent ecosystem: the pieces around an AI assistant that
> L32: |`paseka-engine`|own agent loop: tools, sessions; models only through the qb gateway|
> L46: Python in `hive-py/` until the Rust hive of step P6 replaces it

## 星数曲线

```mermaid
xychart-beta
    title "pasekahq/paseka 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 14
    line [5, 6, 8, 11, 12, 13, 13]
```

2026-11-30 5 → 2026-12-25 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3816a6c71498` · [字段定义](../../DATASET.md)*
