# VasiHemanth/tokentelemetry

⭐ 398 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/VasiHemanth/tokentelemetry) · [官网](https://tokentelemetry.com/docs/) · 个人维护

**面向 AI 编码/自主 agent 的本地 token 与成本观测仪表盘**

以 Node.js/Python 实现的本地观测仪表盘：自动读取各编码 agent 的会话日志（默认日志位置零配置探测），聚合 token 用量、LLM 成本、工具调用、会话轨迹与 plan 输出，提供按项目/模型/agent 的分析视图、预算告警与套餐限额读数，含 Hermes Agent 专属子页与仪表盘插件。数据不出本机，状态存于 ~/.tokentelemetry/ 的可手编 JSON，无数据库。提供一行安装脚本与源码运行两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测 20+ 编码 agent 与 Hermes Agent 的本地日志并统一展示
- 实时 token/成本追踪、预算与告警（仅观察，不阻断 agent）
- 会话轨迹瀑布视图：提示→推理→工具调用→响应
- Hermes Agent 专属 /hermes 页：38 个来源平台、网关健康、cron、子 agent 卡片

## 适用场景

- 同时使用多个编码 agent 时统一查看 token 花费与用量
- 为项目设置月度/周度花费限额并收到告警
- 回看 agent 会话的工具调用与推理过程
- 对比不同模型在自身代码库上的 token 效率

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: **TokenTelemetry** is a free, open-source, 100% local observability dashboard that tracks **token usage**, **LLM co
> L38: TokenTelemetry reads session logs from these agents automatically.

## 星数曲线

```mermaid
xychart-beta
    title "VasiHemanth/tokentelemetry 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 386 --> 399
    line [387, 388, 389, 387, 388, 389, 390, 391, 392, 393, 394, 396, 397, 398]
```

2026-11-25 387 → 2026-12-24 398（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `47f97da8fabe` · [字段定义](../../DATASET.md)*
