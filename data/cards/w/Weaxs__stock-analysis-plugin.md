# Weaxs/stock-analysis-plugin

⭐ 112 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI Agent 用的多市场股票研究工具箱**

以插件/MCP 服务器形式供 AI Agent 调用的股票研究工具集，覆盖 A 股、港股、美股、日股、韩股、台股六个市场，包含 76 个工具与 21 个 Skills，功能涵盖个股分析、全市场多因子选股、YAML 策略回测与盘后复盘。11 个数据源按优先级自动容灾，大部分功能无需 API Key。同一套 Python 工具通过不同安装命令接入 Pi Agent、Hermes、OpenClaw、DeepSeek Harness，或作为 MCP 服务器供 Claude Desktop、Cursor 等客户端使用；另有 dsh 侧栏股票仪表盘。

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

- 76 个工具 + 21 个 Skills，覆盖分析、筛选、回测、复盘
- 11 个数据源按优先级自动 Failover，未配 Key 的自动跳过
- 同时适配 Pi/Hermes/OpenClaw/dsh 及任意 MCP 客户端
- 无状态研究与风险计算工具不保存账户数据

## 适用场景

- 用自然语言让 Agent 分析个股并生成研报
- 按估值、市值等条件做多因子全市场选股
- 用 YAML 描述策略做回测与参数优化
- 每日盘后复盘指数、板块与市场情绪

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 给 AI Agent 用的股票研究工具箱，覆盖 **A 股、港股、美股、日股、韩股、台股**。装进你常用的 Agent 后，直接用自然语言查行情、做个股分析、全市场选股、写策略回测、做盘后复盘。
> L10: 同一套 Python 工具同时支持 Pi Agent、Hermes Agent、OpenClaw、DeepSeek Harness (dsh)，也能作为 MCP 服务器接入 Claude Desktop、Cursor、WorkBu
> L27: 一共 76 个工具、21 个 Skills，11 个数据源自动容灾。大部分功能不需要任何 API Key。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 22 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 22 --> 120
    line [37, 30, 38, 41, 76, 90, 93, 94, 96, 95, 97, 99, 100, 101, 102, 103, 104, 106, 109, 110, 111, 112]
```

2026-11-02 37 → 2026-12-05 112（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8c035bd49abd` · [字段定义](../../DATASET.md)*
