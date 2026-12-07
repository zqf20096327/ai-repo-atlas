# Shadowell/Alpha

⭐ 48 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Shadowell/Alpha) · 个人维护 · 中文 README

**面向 A 股投资者的自进化量化选股与模拟交易系统**

面向 A 股市场的量化选股系统，集成 Kronos 金融 K 线基础模型进行未来 3 日 K 线预测，并通过 Hermes Agent 形成盘后复盘、公告复盘与盘中监控的定时循环。核心机制包括三池漏斗（复合候选池→重点池→买入池）、12 条原子规则的自适应策略中心、公告规则+LLM 双引擎打分、模拟盘账户与费用模型。数据层主源 Tushare，失败时显式降级东方财富/新浪并记录来源。Docker 一键部署，提供 FastAPI 后端（50+ 端点）、WebSocket 推送与 8 标签 Web 界面，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kronos K 线基础模型预测叠加展示，全站统一 30 根历史 + 3 根预测窗口
- Hermes Agent 通过 MCP 暴露 16 个工具，定时复盘与盘中 LLM 监控
- 三池漏斗自动迁池规则与 12 条原子规则的自适应策略中心
- 公告选股规则打分 + 可选 LLM 打分双引擎

## 适用场景

- 我想在 A 股市场用三池漏斗管理从发现到买入的选股流程
- 我想用 K 线预测模型辅助判断个股未来三日走势
- 我想在零资金风险下模拟验证选股策略的胜率与回撤
- 我想让 Agent 盘后自动复盘并输出结构化诊断建议

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L22: **Alpha** is an open-source, self-evolving quantitative stock screening system for the Chinese A-share market. It c
> L45: Alpha 是一个面向 A 股市场的**自进化量化选股系统**。它不只是一个筛选工具——通过集成 **Kronos 金融 K 线基础模型**和 **Hermes Agent 自进化智能体**，Alpha 能够自主观察市场、分析主线

## 星数曲线

```mermaid
xychart-beta
    title "Shadowell/Alpha 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 49
    line [32, 35, 38, 43, 44, 45, 46, 47, 48, 48]
```

2026-11-07 32 → 2026-12-07 48（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `88f8a8a8a4db` · [字段定义](../../DATASET.md)*
