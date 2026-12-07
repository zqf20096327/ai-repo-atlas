# Weaxs/stock-analysis-plugin

⭐ 112 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI Agent 用的六市场股票研究工具箱**

以 Python 工具集形式发布的股票研究插件：77 个工具覆盖行情/K线、财务、资金流、龙虎榜、SEC 申报等数据获取，技术指标分析、多因子选股、YAML 策略回测、盘后复盘、持仓风控与 DCF 估值，另附 22 个按需调用的方法论 Skill。同一套工具通过插件机制接入 Pi Agent、Hermes、OpenClaw、DeepSeek Harness，也可作为 MCP 服务器供 Claude Desktop、Cursor 等客户端调用。需 Python ≥ 3.10，大部分功能无需 API Key；未配置的数据源自动跳过。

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

- 77 个工具 + 22 个 Skills，覆盖 A/HK/US/JP/KR/TW 六市场
- 11 个数据源按优先级 Failover，未配 Key 自动跳过
- YAML 描述策略回测，支持组合再平衡与定投 DCA
- 无状态研究工具不保存账户与持仓数据

## 适用场景

- 用自然语言让 Agent 汇总个股的行情、财务、资金流与舆情研报
- 按 PE/市值等条件做多因子全市场选股
- 用 YAML 定义策略做回测与参数优化
- 盘后做指数、涨停池、龙虎榜与市场情绪复盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 给 AI Agent 用的股票研究工具箱，覆盖 **A 股、港股、美股、日股、韩股、台股**。装进你常用的 Agent 后，直接用自然语言查行情、做个股分析、全市场选股、写策略回测、做盘后复盘。
> L10: 同一套 Python 工具同时支持 Pi Agent、Hermes Agent、OpenClaw、DeepSeek Harness (dsh)，也能作为 MCP 服务器接入 Claude Desktop、Cursor、WorkBu
> L31: 需要本机有 **Python ≥ 3.10**。插件安装时会在包目录下创建 `.venv` 并装好依赖；dsh 和 OpenClaw 默认不执行安装脚本，处理方法见下方注意事项。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 22 --> 120
    line [30, 38, 41, 76, 90, 93, 94, 96, 95, 97, 99, 100, 101, 102, 103, 104, 106, 109, 110, 111, 112, 112]
```

2026-11-07 30 → 2026-12-07 112（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9b5d86cee67d` · [字段定义](../../DATASET.md)*
