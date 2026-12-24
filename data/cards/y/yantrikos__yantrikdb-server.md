# yantrikos/yantrikdb-server

⭐ 184 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/yantrikos/yantrikdb-server) · [官网](https://yantrikdb.com) · 个人维护

**为 AI agent 提供带遗忘、合并与矛盾检测的记忆数据库**

用 Rust 编写的认知记忆引擎，以嵌入式库（Python/Rust）、MCP server 或 HTTP 集群三种形式提供。记录的记忆带重要度与半衰期做时间衰减，think() 合并相似片段、检测矛盾（按主语键控的声明，属性类默认关闭），并提供实体图、主动触发器、从记忆模式派生的个性与程序性记忆。默认用本地 SQLite 存储，提供 15 个 MCP 工具；服务器版支持 openraft HA 集群、Prometheus 指标与静态加密。README 含基准修正声明与未修复的写负载下读崩溃问题记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆时间衰减（可配置半衰期）与相似片段合并（think()）
- 矛盾检测限定在抽取器可识别的关系上，属性声明需显式开启
- 15 个 MCP 工具：remember/recall/forget/correct/think/graph 等
- 服务器版提供 2 选举者+1 见证的 openraft HA 集群与内置 /admin 控制台

## 适用场景

- 给 Claude Code/Cursor 等 MCP 客户端接入持久化 agent 记忆
- 多机或多人共享一个记忆集群
- 替代把全部记忆塞进 CLAUDE.md 的文件式记忆方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107: ## Get started in 60 seconds — Claude Code / Cursor / Windsurf
> L169: Single Rust binary. HTTP + binary wire protocol. 2-voter + 1-witness HA cluster via Docker Compose or Kubernetes. 

## 星数曲线

```mermaid
xychart-beta
    title "yantrikos/yantrikdb-server 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-06", "2026-12-21", "2026-12-24"]
    y-axis "stars" 180 --> 185
    line [181, 182, 183, 184, 184]
```

2026-11-25 181 → 2026-12-24 184（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `2a7871eb12d7` · [字段定义](../../DATASET.md)*
