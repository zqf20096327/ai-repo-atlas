# scope-recall/scope-recall-hermes

⭐ 543 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/scope-recall/scope-recall-hermes) · 个人维护 · 中文 README

**为 AI 编码助手提供本地长期记忆库：可溯源、可修改、可删除**

以本地 SQLite 为唯一事实存储的长期记忆系统，为 Hermes、Codex、Claude Code、WorkBuddy 等 8 个 AI 代理宿主提供对话捕获与召回。结构化声明引用精确来源版本与文本片段，支持词法、结构化声明、日期、向量多通道检索，可选本地 ONNX 交叉编码器重排。含隐私脱敏、作用域隔离、导入导出备份，通过 hooks 与 MCP 接入宿主，提供本地 web UI 供检查、修正与删除记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 SQLite 存储跨 8 个宿主共享，带作用域与项目边界隔离
- 多通道检索（词法/结构化声明/日期/向量）+ 可选本地 ONNX 重排（hs-rerank-1）
- 捕获与词法搜索无需模型密钥，零 API 成本起步
- 本地 web UI（scope-recall ui）可浏览证据、修订或静默记忆

## 适用场景

- 让多个本地 AI 编码代理共享同一份长期记忆
- 需要每条记忆可溯源、防止未验证复述覆盖原有决定
- 隐私敏感场景下本地保存对话记忆并脱敏私有信息

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Local-first, source-backed long-term memory for AI coding and desktop assistants.**
> L20: - **One store across eight hosts, strict isolation.** Connect Hermes, Codex, Claude Code, MiniMax Code, Antigravity
> L100: |**Hermes**|Native memory provider + hooks|Full capture, automatic recall, tools, remote client|Setup and local id

## 星数曲线

```mermaid
xychart-beta
    title "scope-recall/scope-recall-hermes 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 541 --> 544
    line [543, 542, 543, 542, 543, 543]
```

2026-12-16 543 → 2026-12-22 543（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a5ecc04257c7` · [字段定义](../../DATASET.md)*
