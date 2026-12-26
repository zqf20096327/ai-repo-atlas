# loupistai/loupist

⭐ 208 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**本地优先的 AI 投资研究桌面应用：给投资者沉淀带引用的知识**

本地优先的投资研究桌面工作区（macOS Apple Silicon 与 Windows x64），将 AI 对话、引用式研究笔记、K 线图与自选/持仓管理组合在一起。关键机制：AI agent 把验证过的事实写入本地 World 知识图谱（带逐字来源引用）和 Obsidian 风格的 Lens Markdown wiki；附加 0-LLM 精确小数数值检查以确定性方式标记阈值触发；agent 可编写本地采集脚本（SHA-256 校验、人工启动）与 Chart Script 指标。不支持移动端，遥测与账户体系默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- World 知识图谱：事实与报告数字带逐字来源引用，可跨对话复用
- Lens wiki 搭配 0-LLM 精确小数 Checks，零 token 成本触发提示
- Chart Script 指标语言：agent 依据图上手绘内容编写并实时应用
- 本地定时投资 bot、经纪商/交易所 Open API 与自定义 MCP 接入

## 适用场景

- 跨多轮对话沉淀带引用的个股研究与供应链图谱
- 让 agent 生成自定义指标与突破提醒并回测应用
- 本地脚本同步经纪商持仓与实时行情（密钥不出对话）
- 每日定时生成自选列表与财报/公告监控简报

## 场景标签

`知识图谱` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L41: Turn on **Knowledge** in chat and your AI agent stops starting from zero. As it reads earnings calls, filings, tran
> L74: - **Portfolio & Watchlist**: Track global equities, FX, and digital assets across live and paper books with multi-c

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 228
    line [8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196, 203, 205, 208, 208]
```

2026-11-27 8 → 2026-12-26 208（+200）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3491eeb18061` · [字段定义](../../DATASET.md)*
