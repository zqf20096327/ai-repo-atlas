# VasiHemanth/tokentelemetry

⭐ 399 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/VasiHemanth/tokentelemetry) · [官网](https://tokentelemetry.com/docs/) · 个人维护

**本地 AI 编码/自主 Agent 的 token 用量与成本遥测面板**

本地运行的可观测性面板：自动读取多个 AI 编码 Agent（Claude Code、Gemini CLI、Codex、Cursor 等）与自主 Agent（Hermes）的会话日志，汇总 token 用量、LLM 成本、工具调用瀑布、会话轨迹与 plan 输出，提供预算告警（只观测不阻断）与计划额度读取。100% 本地存储于 ~/.tokentelemetry/，无数据库，状态为可手改 JSON；可选匿名产品使用统计与更新检查为仅有的出站调用。通过一行脚本或 git clone 安装，Node.js 20.9+/Python 3.9+ 运行。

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

- 自动检测已装 Agent 的默认日志位置，零配置接入
- 预算与告警为观察性设计，不阻断 Agent 运行
- Hermes Agent 专属 /hermes 面板，覆盖 38 个来源平台
- 数据全部本地存储，无数据库，状态为手改 JSON

## 适用场景

- 统计各 AI 编码 Agent 在项目上的 token 花费与成本
- 回放 Agent 会话轨迹，查看工具调用与推理链
- 为多 Agent 使用设置月度/滚动预算并接收告警
- 读取各 Agent 订阅计划的额度窗口与重置时间

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: **TokenTelemetry** is a free, open-source, 100% local observability dashboard that tracks **token usage**, **LLM co
> L38: TokenTelemetry reads session logs from these agents automatically.

## 星数曲线

```mermaid
xychart-beta
    title "VasiHemanth/tokentelemetry 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 386 --> 400
    line [388, 389, 387, 388, 389, 390, 391, 392, 393, 394, 396, 397, 398, 399]
```

2026-11-27 388 → 2026-12-26 399（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1c52e6f8c21d` · [字段定义](../../DATASET.md)*
