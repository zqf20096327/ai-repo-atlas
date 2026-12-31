# Weaxs/stock-analysis-plugin

⭐ 127 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI Agent 用的股票分析插件与 MCP Server，覆盖六个股票市场**

为 Pi Agent、Hermes Agent、OpenClaw、DeepSeek Harness 等 Agent 宿主以及 Claude Desktop、Cursor、WorkBuddy（经 MCP）提供股票数据与分析工具：跟踪自选股、读取财报、按市值/PE/营收增速等条件筛选股票、用 YAML 定义策略回测，另含反向 DCF、持仓穿透、组合风险等 27 个 Skills 和 83 个工具。支持 A 股、港股、美股、日股、韩股、台股，各市场数据覆盖不同且行情可能延迟；查基础行情无需 API Key，需 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 A 股、港股、美股、日股、韩股、台股六个市场
- 27 个 Skills 与 83 个工具，含财报排雷、反向 DCF、持仓穿透
- 策略回测支持从完整 YAML 示例开始，输出交易次数、最大回撤与扣费收益
- dsh/Pi Roam 提供股票仪表盘，支持对比、估值分位与财报日历

## 适用场景

- 让 AI 助手每日复核自选股中最值得关注的变化
- 核对财报数据并拆分事实与推断，跟踪投资逻辑是否仍成立
- 按市值、PE、营收增速等条件筛选股票并回测策略

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L15: 准备好 **Python 3.10 或更高版本**，然后选你正在用的客户端。查基础行情无需申请 API Key。
> L24: |Claude Desktop / Cursor / WorkBuddy（MCP）|`python -m pip install stock-analysis-plugin`，运行 `stock-analysis-mcp`|MCP

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 104 --> 129
    line [106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 123, 124, 125, 127]
```

2026-12-01 106 → 2026-12-31 127（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `ee50a6e3834a` · [字段定义](../../DATASET.md)*
