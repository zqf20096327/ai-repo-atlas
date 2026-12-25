# Weaxs/stock-analysis-plugin

⭐ 123 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**为 AI Agent 提供六市场股票研究工具集与技能的插件**

以插件/MCP 服务形式为多个 AI Agent 宿主（Pi、Hermes、OpenClaw、DeepSeek Harness）以及 Claude Desktop、Cursor 等 MCP 客户端提供股票研究能力：覆盖 A/港/美/日/韩/台六个市场，包含工具集与分析工作流技能，支持财报查询、选股筛选、估值反推、策略回测、组合风险计算等。查基础行情无需 API Key，可选配置备用数据源、新闻搜索与 SEC 数据；另有 dsh 股票仪表盘侧栏与独立 CLI（终端运行、JSON 输出）。要求 Python 3.10 以上。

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

- 覆盖 A 股/港股/美股/日股/韩股/台股六市场行情与基本面数据
- 以插件/MCP 服务形式接入 Pi、Hermes、OpenClaw、DeepSeek Harness 及任意 MCP 客户端
- 包含分析、选股筛选与策略回测的工具集与工作流 Skills
- 查基础行情无需申请 API Key，可选启用备用数据源与新闻/舆情/SEC 数据

## 适用场景

- 让 AI 助手帮我核对自选股最新财报变化并列出数据来源
- 按市值、PE、营收增速等条件做选股筛选
- 用 RSI 等策略对个股做历史回测并查看回撤与收益
- 在 dsh 侧栏仪表盘跟踪六市场自选股行情

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L24: |Claude Desktop / Cursor / WorkBuddy（MCP）|`python -m pip install stock-analysis-plugin`，运行 `stock-analysis-mcp`|MCP

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 100 --> 125
    line [102, 103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 123, 123]
```

2026-11-26 102 → 2026-12-25 123（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8fadba299d37` · [字段定义](../../DATASET.md)*
