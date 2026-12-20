# badhope/world-walker

⭐ 21 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/badhope/world-walker) · [官网](https://badhope.github.io/world-walker/) · 个人维护 · 中文 README

**单机 AI 桌面 RPG 引擎：LLM 写场景，引擎管数值**

面向单人玩家的 AI 桌上角色扮演引擎：任何 OpenAI 兼容 /chat/completions 端点可担任 GM（生成叙事），引擎用 221 条规则函数负责数值结算、存档与回放，每回合输出场景卡与有界状态差异。提供 7 个世界、9 个模板、power/balanced/hardcore 三种模式，28 个玩家工具与 74 个 MCP 工具，可通过任意 MCP 客户端接入外部 agent。Python 实现，零运行时依赖（mcp 为可选），支持 Android APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任何 OpenAI 兼容端点均可担任 GM，无提供商锁定
- 221 条规则函数负责数值、存档与回放，模型只写场景
- 提供 74 工具 MCP 接口与 28 玩家工具两条接入路径
- 同一状态文件驱动回放、Markdown 报告与 Android 版

## 适用场景

- 单人跑 AI 主持的桌上 RPG 战役
- 通过 MCP 让外部 agent 作为 GM 宿主调用游戏工具
- 在 Android 手机上本地游玩并保留存档与模型密钥

## 场景标签

 · 领域:游戏/互动叙事

## 证据(README 行号)

> L10:  A single-player AI tabletop RPG engine. The model writes the scene; the engine owns the truth.
> L97: ## Connect an agent over MCP

## 星数曲线

```mermaid
xychart-beta
    title "badhope/world-walker 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1efe95dbc472` · [字段定义](../../DATASET.md)*
