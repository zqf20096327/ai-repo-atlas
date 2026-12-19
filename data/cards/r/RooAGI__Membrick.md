# RooAGI/Membrick

⭐ 550 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**为 AI 编码 agent 提供跨会话持久记忆的本地存储层**

开源、本地优先的 agent 记忆层：将项目的会话、决策、文档与代码存入 `.membrick/memory/` 共享存储，跨会话检索当前有效的答案而非相似的历史内容，捕获矛盾、过期声明与术语漂移。关键词加实体/图信号的检索，无嵌入、无向量库、无服务端部署。通过 cargo 安装 CLI，支持 MCP 工具、本地 dashboard、Python/Rust/HTTP 接入，适配 Claude Code、Codex、Gemini CLI 等 8 个 agent 环境。当前 v0.10.1，处于活跃开发中，发布路径使用启发式后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个 agent 共享同一项目记忆存储，一个 agent 记录的决策对其他可见
- 当前态检索：将现行证据排在被取代的旧指导之前，并附来源
- 无嵌入/无向量库的关键词+实体+图信号检索，平均单次搜索 3.48ms（自报基准）
- 本地只读 dashboard 展示记忆内容与搜索反馈

## 适用场景

- 让 Claude Code/Codex 等编码 agent 记住架构决策与 API 约定的最新版本
- 多个编码 agent 工具之间共享同一份项目记忆
- 本地保存会话记录并检索，数据不出本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: # Membrick: persistent memory for AI coding agents
> L20: 8 agent harnesses. 1 shared project memory. No embedding, database, or
> L44: - Remembers sessions, decisions, docs, and code across sessions

## 星数曲线

```mermaid
xychart-beta
    title "RooAGI/Membrick 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 603
    line [11, 61, 88, 115, 143, 177, 242, 291, 353, 366, 398, 449, 459, 461, 465, 471, 475, 478, 493, 529, 550]
```

2026-11-20 11 → 2026-12-19 550（+539）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `05f4f11f683a` · [字段定义](../../DATASET.md)*
