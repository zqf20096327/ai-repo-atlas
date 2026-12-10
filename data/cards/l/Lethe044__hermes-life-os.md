# Lethe044/hermes-life-os

⭐ 251 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Lethe044/hermes-life-os)

**本地优先的个人生活记录 OS：情绪、睡眠、任务与跨维度记忆**

基于 Python 的个人生活管理工具，覆盖情绪、睡眠、饮食、运动、习惯、任务、财务、物品等 14 类记录，提供 406 个工具并通过自然语言调用。核心机制包括：基于 Pearson 系数（含 1-2 天滞后）的相关性分析（纯 Python 标准库实现）、模式检测、定时简报（Cron）与奖励函数驱动的个性化训练。LLM 后端自动检测 API key，也支持完全脱离语言模型从 shell 直接运行每个工具，数据本地存储、无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 406 个工具覆盖生活记录、任务、财务、物品、复盘等场景
- 纯 Python 标准库的相关性引擎（同日+滞后 1-2 天，|r|>=0.4 才呈现）
- 四种 LLM 后端自动检测，可完全离线本地运行
- 支持无语言模型的纯 shell 使用方式与 Docker 部署

## 适用场景

- 用自然语言记录情绪、睡眠、饮食并查看趋势
- 让系统自动发现睡眠与情绪等指标间的关联
- 每日简报与每周复盘的生活节奏管理

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L12: **The personal OS that grows with you.** Track how you feel, plan your day, keep your life
> L199: ### Use it without an AI model
> L201: Every tool also runs straight from the shell, with no language model and no API key:

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-life-os 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10"]
    y-axis "stars" 236 --> 252
    line [237, 239, 241, 242, 243, 244, 245, 246, 247, 246, 247, 248, 249, 251, 251]
```

2026-11-11 237 → 2026-12-10 251（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `284356d86f04` · [字段定义](../../DATASET.md)*
