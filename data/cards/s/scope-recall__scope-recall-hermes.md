# scope-recall/scope-recall-hermes

⭐ 552 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/scope-recall/scope-recall-hermes) · 个人维护 · 中文 README

**给 AI 编码/桌面助手提供本地长期记忆的 SQLite 存储与召回工具**

本地优先的长期记忆层：把 AI 主机会话写入单一 SQLite 存储，结构化声明附带源文本与版本出处，支持按作用域/受众隔离，可跨八个主机共享同一存储。检索融合词法、结构化声明、日期与向量通道，可选本地 ONNX 交叉编码器重排；捕获与词法检索无需任何模型 key。提供 setup 命令、本地 Web UI、导入/导出/备份、私密模式与脱敏，README 给出三个记忆基准上的密封盲测数据。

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

- 单 SQLite 存储，声明引用精确源版本与文本片段
- 多通道检索（词法/结构化声明/日期/向量）加可选本地 ONNX 重排
- 连接八个主机（Hermes、Codex、Claude Code 等），条目按作用域与工作树隔离
- 无需模型 key 即可捕获与词法检索；含私密模式与密钥清洗

## 适用场景

- 让编码助手跨会话记住项目决策并能溯源验证
- 多个 agent 共享同一份本地记忆且互相隔离
- 本地隐私优先：不外发对话、自动脱敏与私密暂停

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Local-first, source-backed long-term memory for AI coding and desktop assistants.**
> L57:     I["Native Provider / Hooks / MCP"]
> L100: |**Hermes**|Native memory provider + hooks|Full capture, automatic recall, tools, remote client|Setup and local id

## 星数曲线

```mermaid
xychart-beta
    title "scope-recall/scope-recall-hermes 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 541 --> 554
    line [543, 542, 543, 542, 543, 544, 546, 548, 553, 553]
```

2026-12-16 543 → 2027-01-02 553（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d28972c07b24` · [字段定义](../../DATASET.md)*
