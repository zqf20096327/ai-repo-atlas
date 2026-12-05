# Lethe044/hermes-life-os

⭐ 249 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Lethe044/hermes-life-os) · 个人维护

**本地优先的个人生活 OS：AI Agent 记录并连接你的情绪、睡眠、习惯与任务**

面向个人的本地优先生活管理工具，覆盖情绪、睡眠、营养、习惯、任务、日程、财务、社交等 14 类追踪（384 个工具），通过自然语言对话调用对应工具完成记录与查询。基于 Hermes Agent 的记忆、技能、定时简报（Cron）、子代理与奖励函数机制；相关性引擎用纯 Python 标准库计算 Pearson 相关及滞后相关。支持四种 LLM 后端（含完全本地免 API key 的 Ollama），也可不经模型直接用 CLI 运行每个工具。数据存于本地，可选加密，无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 384 个自然语言可调用的生活管理工具（实验、提醒、日历导出、周回顾等）
- Hermes Agent 记忆+技能+Cron 定时简报+子代理并行模式检测
- 纯标准库实现的相关性引擎，含 1-2 天滞后的预测性相关
- 支持 Ollama 本地运行（免 API key），也可通过 CLI 完全脱离模型使用

## 适用场景

- 每天用自然语言记录情绪、睡眠、饮食并获取模式分析
- 让 Agent 围绕空闲时间规划一天并做每周回顾
- 用自建实验和滞后相关找出影响睡眠/精力的因素
- 与 Ollama 搭配在完全离线、无账号的环境下使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: Ask in plain language; Hermes calls the right tool and answers from your own data.
> L84: Every morning it briefs you. Every evening it reflects with you.
> L176: Works with four LLM backends - pick whichever you already have. The

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-life-os 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 218 --> 251
    line [229, 220, 236, 237, 239, 241, 242, 243, 244, 245, 246, 247, 246, 247, 248, 249, 249]
```

2026-11-02 229 → 2026-12-05 249（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `828b0a0da431` · [字段定义](../../DATASET.md)*
