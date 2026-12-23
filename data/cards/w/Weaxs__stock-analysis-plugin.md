# Weaxs/stock-analysis-plugin

⭐ 122 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**面向 AI agent 的股票研究工具包：73+ 工具与技能覆盖多市场**

为 AI agent 提供股票研究能力的插件工具包，覆盖 A 股、港股、美股、日股、韩股、台股六个市场。通过 Pi、Hermes、OpenClaw、DeepSeek Harness 等客户端安装，或以 MCP 服务器形式供 Claude Desktop、Cursor 等接入。功能包括行情查询（基础行情无需 API Key）、选股筛选、策略回测（YAML 配置）、财报分析等。基础行情查询无需申请 API Key；基础行情查询无需 API Key，可选配置支持备用数据源、新闻搜索与 SEC 数据；另提供独立 CLI 方式在终端运行并输出 JSON。行情数据可能延迟，各市场数据覆盖不同。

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

- 通过插件/MCP 接入 Pi、Hermes、OpenClaw、DeepSeek Harness 等客户端
- 覆盖 A/港/美/日/韩/台六个市场的行情查询、筛选与回测
- 支持反向 DCF 估值、财报排雷、持仓穿透等分析工作流
- 提供 dsh 股票仪表盘与独立 CLI（JSON 输出）两种非对话使用方式

## 适用场景

- 让 AI 助手每日复核自选股的重要变化
- 用自然语言做条件选股与策略回测
- 复盘持仓组合的重叠个股与风险敞口

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L8: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L18: |Pi Agent|`pi install npm:stock-analysis-plugin`|Pi 接入指南|
> L79: - 独立 CLI 使用 · 在终端运行 Python 命令，读取 JSON 输出。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 99 --> 124
    line [101, 102, 103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 122]
```

2026-11-24 101 → 2026-12-23 122（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `787726cf2c85` · [字段定义](../../DATASET.md)*
