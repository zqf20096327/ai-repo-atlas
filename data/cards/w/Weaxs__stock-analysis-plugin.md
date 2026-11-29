# Weaxs/stock-analysis-plugin

⭐ 104 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI Agent 用的六市场股票研究工具箱：75 工具 + 21 Skills**

面向 AI Agent 的股票研究插件，覆盖 A/港/美/日/韩/台六个市场，功能包括个股分析、多因子选股、YAML 策略回测、盘后复盘、持仓风控和 18 套策略方法论 Skill。同一套 Python 工具通过插件机制接入 Pi Agent、Hermes、OpenClaw、DeepSeek Harness，也可作为 MCP 服务器接入桌面客户端。数据源按优先级自动容灾，11 个数据源中多数无需 API Key 即可使用；部分研究工具标注为 not_validated，自选股与账户数据不做持久化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 75 个工具 + 21 个 Skills，覆盖数据获取、分析计算、筛选回测、搜索舆情、报告渲染
- 六个市场的代码格式识别与多数据源 Failover 链（如 A 股：腾讯→东财→tushare→新浪）
- YAML 策略回测 DSL，支持参数优化与滚动样本外验证
- 大部分功能无需 API Key；提供独立 CLI，输出 JSON

## 适用场景

- 用自然语言让 Agent 分析个股、汇总研报
- 多因子条件筛选全市场股票并让模型排序
- 用 YAML 描述买卖条件做策略回测与调参
- 盘后复盘：涨停池、龙虎榜、板块轮动与市场情绪

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 给 AI Agent 用的股票研究工具箱，覆盖 **A 股、港股、美股、日股、韩股、台股**。装进你常用的 Agent 后，直接用自然语言查行情、做个股分析、全市场选股、写策略回测、做盘后复盘。
> L10: 同一套 Python 工具同时支持 Pi Agent、Hermes Agent、OpenClaw、DeepSeek Harness (dsh)，也能作为 MCP 服务器接入 Claude Desktop、Cursor、WorkBu
> L27: 一共 75 个工具、21 个 Skills，11 个数据源自动容灾。大部分功能不需要任何 API Key。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 21 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29"]
    y-axis "stars" 23 --> 111
    line [33, 34, 35, 36, 37, 30, 38, 41, 76, 90, 93, 94, 96, 95, 97, 99, 100, 101, 102, 103, 104]
```

2026-10-27 33 → 2026-11-29 104（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `14135407fb87` · [字段定义](../../DATASET.md)*
