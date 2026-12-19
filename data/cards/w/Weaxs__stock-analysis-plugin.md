# Weaxs/stock-analysis-plugin

⭐ 122 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**AI agent 的股票研究工具集：六市场行情、筛选与回测**

为 Pi Agent、Hermes、OpenClaw、DeepSeek Harness 及 MCP 客户端提供的股票研究插件，覆盖 A股/港股/美股/日股/韩股/台股六个市场。用户以中文对话查询行情、读财报、按市值/PE/增速等条件筛选、用 YAML 定义策略回测（交易次数/最大回撤/扣费收益），并有组合风险计算、涨跌分布复盘等功能。基础行情无需 API Key，可选配置备用数据源、新闻搜索、舆情与 SEC 数据，也可脱离客户端以独立 CLI 运行输出 JSON。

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

- 73 个工具 + 26 个 Skills，覆盖行情、财报、选股、回测、组合风险
- 支持 A/HK/US/JP/KR/TW 六个市场的代码查询
- 通过 Pi/Hermes/OpenClaw/dsh 插件或 MCP 接入 Claude Desktop、Cursor、WorkBuddy
- 基础行情无需申请 API Key，另提供独立 CLI 的 JSON 输出

## 适用场景

- 用自然语言查贵州茅台等股票的财报要点与经营现金流
- 按市值、PE、营收增速条件从 A 股筛选标的
- 用 RSI 等策略对个股做历史回测并与买入持有比较
- 在 dsh 仪表盘跟踪 30 只自选股的当日表现

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 在 Pi、Hermes、OpenClaw 或 DeepSeek Harness 里，用中文查行情、读财报、筛股票、回测策略。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP 接入。
> L14: 准备好 **Python 3.10 或更高版本**，然后选你正在用的客户端。查基础行情无需申请 API Key。
> L66: - 26 个 Skills · 按分析方法选择工作流。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 97 --> 123
    line [99, 100, 101, 102, 103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 121]
```

2026-11-20 99 → 2026-12-19 121（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `22e84e193b3d` · [字段定义](../../DATASET.md)*
