# Posyra/context-insight

⭐ 3 · C# · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Posyra/context-insight) · 个人维护 · 中文 README

** Everywhere AI 客户端的词元、缓存与费用用量分析面板**

一个运行在 Everywhere 桌面应用内的社区 mod，以仪表盘形式展示每日词元、请求与费用估算，并支持按日期、聊天、回合逐级下钻到请求时间线、工具调用、技能与 MCP 服务器引用。读取宿主的 statistics.db、chat-v2.db 与缓存的 models-dev.json 价格表，本地分析、无遥测、无网络客户端。需 Everywhere 桌面版 1.x，通过 ZIP 导入安装，另提供可选的 Chatlet/Framelet 伴生 mod。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按日期/聊天/回合下钻的用量时间线与增长条对比
- 统计技能与 MCP 服务器调用引用（按 SKILL.md 路径与服务器 ID 分组）
- 本地价格目录估算费用，无遥测、无网络客户端
- 支持以 ZIP 导入安装，兼容 Windows/macOS/Linux

## 适用场景

- 追踪某次对话膨胀由哪个请求导致
- 查看每日/7天/30天的词元与费用走势
- 核对一次聊天中调用了哪些技能与 MCP 服务器

## 场景标签

 · 领域:开发者工具/LLM 用量监控

## 证据(README 行号)

> L58: Requires Everywhere desktop `>=1.0.0-canary.20261214.40` and `<2.0.0`.
> L124: This independent community mod has no telemetry or network client. It reads `statistics.db`, session metadata from

## 星数曲线

```mermaid
xychart-beta
    title "Posyra/context-insight 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bdd7bcf5161c` · [字段定义](../../DATASET.md)*
