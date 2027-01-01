# 847850277/shrimp-memory

⭐ 56 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/847850277/shrimp-memory) · 个人维护 · 中文 README

**本地优先的 Rust MCP 记忆服务，沉淀 AI 编程会话为知识树**

一个 Local-first / Self-hosted 的 Rust 工程时态记忆服务，通过 Codex/Antigravity 的 Stop Hook 自动采集 AI 编程会话，经 LLM 后台提炼为「话题 → 知识卡片 → 原始 Run 证据」三层结构，卡片带 revision_no 乐观锁与历史快照原地演进。数据存储于本地单文件 SQLite 或自建 MySQL，新模型接入 /mcp 即可继承历史上下文。内置 Web 控制台与 JSON API，无 ADMIN_TOKEN 时写接口不设防；SQLite 依赖 Rust 工具链编译，MySQL 部署需 Docker Compose v2.23.1+。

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

- Topic → Memory → Run 三层结构，每条结论可回溯到原始对话证据
- Stop Hook 无感采集 Codex/Antigravity 会话，后台静默提炼与话题归类
- 零依赖 SQLite 单机模式与 Docker Compose + MySQL 多端同步两种部署
- 召回采用 BM25 与本地词向量融合排序，不额外调用 LLM

## 适用场景

- 把每日 AI 结对编程中的架构权衡与踩坑结论沉淀为可检索资产
- 换用不同模型或新开会话时让 Agent 继承既往工程上下文
- 多台开发机通过 SSH 隧道共享同一云端记忆库
- 在 Web 控制台浏览话题、校准记忆状态并合并话题

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Shrimp Memory** 是一个 **Local-first / Self-hosted** 的 Rust 工程时态记忆服务：
> L200: 服务实现标准 Streamable HTTP MCP，支持 `initialize` / `ping` / `resources/list` / `resources/read`（`memory://protocol`）/ `t
> L223: ### 3. 接入 Antigravity / Codex

## 星数曲线

```mermaid
xychart-beta
    title "847850277/shrimp-memory 星数(近 15 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 60
    line [10, 12, 15, 17, 24, 29, 33, 36, 46, 49, 53, 54, 55, 56, 56]
```

2026-12-05 10 → 2027-01-01 56（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `08737355f4a4` · [字段定义](../../DATASET.md)*
