# RooAGI/Membrick

⭐ 599 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**为 AI 编码 agent 提供本地持久化记忆层，追踪当前有效信息**

Rust 编写的开源 agent 记忆组件：把项目决策、会话转录、文档和代码存入本地 .membrick/memory/ 存储，用关键词加实体与图信号检索，将当前证据排在被取代内容之前并附来源，可检测矛盾、过期论断与术语漂移。不使用嵌入模型、向量数据库或 LLM，数据不出本机。提供 CLI、Python/Rust API、HTTP 服务器与只读 dashboard；membrick install 为 8 种 agent 接入并安装 20 个 skills，v0.12.0 发布于 crates.io/npm/PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个 agent 共享同一本地项目记忆存储
- supersession 机制区分当前答案与历史版本
- 关键词+实体+图检索，无嵌入与 LLM
- 本地只读 dashboard 展示记忆内容与检索审查

## 适用场景

- 让 Claude Code/Codex 等 agent 跨会话记住项目决策
- 检索时自动忽略已被取代的过期文档内容
- 审查 agent 记忆中的矛盾与术语漂移

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: # Membrick: persistent memory for AI coding agents
> L24: Membrick is open-source, local-first **AI agent memory** for Claude Code,
> L137: Search is keyword-based plus entity and graph signals. No embeddings, no

## 星数曲线

```mermaid
xychart-beta
    title "RooAGI/Membrick 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 37 --> 650
    line [88, 115, 143, 177, 242, 291, 353, 366, 398, 449, 459, 461, 465, 471, 475, 478, 493, 529, 550, 578, 594, 595, 597, 598, 599, 599]
```

2026-11-28 88 → 2026-12-27 599（+511）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `2adcf46f7333` · [字段定义](../../DATASET.md)*
