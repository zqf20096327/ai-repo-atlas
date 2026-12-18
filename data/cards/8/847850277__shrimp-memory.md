# 847850277/shrimp-memory

⭐ 53 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/847850277/shrimp-memory) · 个人维护 · 中文 README

**给 AI 编程 Agent 提供本地化时态记忆树的 MCP 服务器**

Local-first 的 Rust MCP 记忆服务：通过 Stop Hook 无感采集 Codex/Antigravity 等 Agent 的工程交互，后台用 LLM 做摘要、打标与归纳，沉淀为「话题 → 知识系列（版本演进/并列/冲突）→ 原始证据链」三层结构；召回采用 SQL 历史关键词 + BM25 + 版本/可信度加权。Agent 经 MCP 读写，人类经内置 Web 控制台审阅校准。存储支持零依赖 SQLite 或自建 MySQL，MIT 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop Hook 自动采集工程会话并后台异步提纯为版本化知识树
- MCP 工具面支持记忆召回、话题下钻与跨项目全历史检索
- 单个 Rust 二进制内置零前端构建依赖的 Web 演进树控制台
- SQLite 静态编入二进制零依赖启动，MySQL 支持多端共享

## 适用场景

- 让 Codex/Antigravity 新会话继承历史工程上下文
- 多台开发机共享同一份云端工程记忆库
- 回溯某次架构决策的原始对话与代码现场

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Shrimp Memory** 是一个 **Local-first / Self-hosted** 的 Rust 工程时态记忆服务：
> L174: 服务实现标准 Streamable HTTP MCP，支持 `initialize` / `ping` / `resources/list` / `resources/read`（`memory://protocol`）/ `t

## 星数曲线

```mermaid
xychart-beta
    title "847850277/shrimp-memory 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 6 --> 57
    line [10, 12, 15, 17, 24, 29, 33, 36, 46, 49, 53]
```

2026-12-05 10 → 2026-12-18 53（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bd22baeeab5d` · [字段定义](../../DATASET.md)*
