# 410979729/scope-recall-hermes

⭐ 541 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/410979729/scope-recall-hermes) · 个人维护 · 中文 README

**为编码 agent 提供本地长期记忆的 SQLite 存储与检索工具**

以本地 SQLite 为唯一事实来源的长期记忆系统，被 Claude Code、Codex、Hermes、WorkBuddy、DeepSeek Harness 等 agent 宿主共享使用；对话原文入库，模型抽取的事实与向量保持可溯源、可重建。通过 pip 安装后运行 setup 检测宿主并配置钩子或 MCP 服务，无模型路由时仍支持原文检索。提供本地管理页面用于浏览、更正、删除与导入导出记忆，并支持隐私模式、多 agent 共享一个存储与卸载保留数据。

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

- 单一 SQLite 存储，向量与派生事实可重建，原文可溯源
- 自动召回按词法覆盖或向量相似度门槛注入 0-6 条记录
- 本地管理页面支持中英文浏览、更正、删除与导出
- 多 agent 通过 attach 共享同一存储，删除全局生效

## 适用场景

- 让多个编码 agent 共享同一份长期记忆
- 检索并核验 agent 会话中记录的事实来源
- 需要隐私模式控制记忆捕获范围的个人开发环境

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: This checkout is `4.0.4.dev0`, a development version; the newest release is `4.0.3`. Local, source-backed memory sha
> L29: Agents can hand off a task across entries, with one receiving entry and a bounded session-start report.
> L117: The `codex` extra adds the MCP SDK. NumPy provides mapped retrieval and exact full-vector

## 星数曲线

```mermaid
xychart-beta
    title "410979729/scope-recall-hermes 星数(近 21 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-10-22", "2026-10-23", "2026-10-24", "2026-10-25", "2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 372 --> 557
    line [387, 415, 435, 448, 456, 464, 477, 481, 490, 495, 500, 509, 512, 518, 464, 534, 540, 541, 542, 541, 541]
```

2026-10-18 387 → 2026-12-15 541（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `99d88e8d8295` · [字段定义](../../DATASET.md)*
