# Weaxs/stock-analysis-plugin

⭐ 123 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI agent 用的股票研究工具包：查询、筛选与回测**

为 AI agent 宿主提供股票研究能力的插件/MCP 服务器：覆盖 A 股、港股、美股、日股、韩股、台股六个市场，提供工具与按分析方法组织的 Skills 工作流，支持行情查询、财报核对、选股筛选、估值反推、策略回测、组合风险计算等任务。通过 Pi、Hermes、OpenClaw、DeepSeek Harness 等宿主安装，也可作为 MCP 服务器供 Claude Desktop、Cursor、WorkBuddy 接入，另有独立 CLI 方式在终端运行并输出 JSON。查基础行情无需 API Key，行情可能延迟，各市场数据口径不同。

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

- 73 个工具 + 26 个 Skills，覆盖 A/HK/US/JP/KR/TW 六市场
- 支持行情查询、财报核对、选股、反向 DCF、回测、组合风险计算
- 多种接入方式：Pi/Hermes/OpenClaw/dsh 插件与 MCP 服务器
- 提供独立 CLI，终端运行并读取 JSON 输出

## 适用场景

- 让 agent 日常盯自选股变化并复核投资逻辑
- 按市值、PE、营收增速等条件筛选股票
- 用 YAML 定义策略对个股做回测
- 穿透视察 ETF 底层持仓的重叠个股

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L17: |你在用|安装|详细说明|
> L24: |Claude Desktop / Cursor / WorkBuddy（MCP）|`python -m pip install stock-analysis-plugin`，运行 `stock-analysis-mcp`|MCP

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 100 --> 125
    line [102, 103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 123]
```

2026-11-25 102 → 2026-12-24 123（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d252f95c62d5` · [字段定义](../../DATASET.md)*
