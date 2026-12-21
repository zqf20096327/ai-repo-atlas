# Weaxs/stock-analysis-plugin

⭐ 122 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**给 AI agent 用的六市场股票研究插件：73 工具 + 21 技能**

为 AI agent 宿主提供股票研究工具的插件包：内置 73 个工具与 21 个 Skills，覆盖 A 股/港股/美股/日股/韩股/台股六个市场，支持财报查询、条件选股、反向 DCF 估值、财报风险检查、持仓穿透、行情复盘与策略回测。通过 Pi Agent、Hermes、OpenClaw、DeepSeek Harness 的插件机制安装，或以 MCP 服务器形式接入 Claude Desktop、Cursor、WorkBuddy；也可作为独立 CLI 在终端运行输出 JSON。查基础行情无需 API Key，进阶可配置备用数据源与新闻搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 73 个工具 + 21 个 Skills 覆盖分析、选股与回测
- 支持 A/HK/US/JP/KR/TW 六个市场的代码查询
- 兼容 MCP 协议客户端与 dsh 股票仪表盘（最多 30 只自选股）
- 查基础行情无需申请 API Key

## 适用场景

- 让 AI 助手追踪自选股当日重要变化并复核原有判断
- 按市值、PE、营收增速等条件筛选 A 股
- 用 RSI 等策略对个股做历史回测并计算最大回撤
- 检查财报中的现金转化、应计利润等风险信号

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L22: |Claude Desktop / Cursor / WorkBuddy（MCP）|`python -m pip install stock-analysis-plugin`，运行 `stock-analysis-mcp`|MCP

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 98 --> 124
    line [100, 101, 102, 103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 122]
```

2026-11-22 100 → 2026-12-21 122（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1afb91b4e20e` · [字段定义](../../DATASET.md)*
