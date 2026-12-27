# RooAGI/Membrick

⭐ 599 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/RooAGI/Membrick) · [官网](https://rooagi.github.io/Membrick/) · 组织维护

**AI 编码 agent 的本地持久记忆层，跨会话保留当前有效事实**

本地优先的 AI agent 记忆存储：将项目的决策、会话、文档与代码跨会话保存到项目内 `.membrick/memory/` 目录，检索时按证据时间排序，返回当前有效答案而非被取代的旧内容，并检测矛盾、过期声明与术语漂移。以关键词加实体与图信号检索，不使用嵌入、向量库或 LLM。提供 CLI、Python/Rust SDK、本地 HTTP 服务器与只读仪表盘，通过 MCP 工具与 8 个编码 agent 共享同一存储。安装用 cargo 从源码编译，当前为 v0.14.0，查询路径为启发式后端，模型支持语义尚在实验分支。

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

- 8 个 agent 共享同一项目记忆存储，跨工具可见
- 关键词+实体+图信号检索，无嵌入、无向量库、无 LLM 调用
- 区分当前答案与历史版本，标记被取代的过期声明
- 会话逐字捕获为可搜索文档，附带只读本地仪表盘

## 适用场景

- 让 Claude Code/Codex/Gemini CLI 跨会话记住项目决策与配置
- 检索'当前仍然成立'的架构决定而非旧文档内容
- 本地环境保存 agent 会话记录并随时审查记忆内容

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1d928fc014b0` · [字段定义](../../DATASET.md)*
