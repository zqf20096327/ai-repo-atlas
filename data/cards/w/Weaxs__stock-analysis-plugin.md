# Weaxs/stock-analysis-plugin

⭐ 125 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Weaxs/stock-analysis-plugin) · [官网](https://www.npmjs.com/package/stock-analysis-plugin) · 个人维护 · 中文 README

**面向 AI Agent 的股票研究工具包，覆盖六个市场**

以 Agent 插件/MCP 服务形式提供的股票研究工具包：README 标注包含工具与 Skills（L83-84 写为 27 个 Skills、83 个工具，仓库描述写 73 tools + 21 skills），支持财报查询、选股筛选、估值反推、策略回测、组合风险计算与持仓穿透，覆盖 A 股、港股、美股、日股、韩股、台股六市场。通过 Pi Agent、Hermes、OpenClaw、DeepSeek Harness 安装接入，Claude Desktop、Cursor、WorkBuddy 走 MCP；查基础行情无需 API Key，另提供终端独立 CLI 输出 JSON。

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

- 覆盖 A/HK/US/JP/KR/TW 六市场行情与财报数据
- 提供财报排雷、反向 DCF 估值、RSI 策略回测等分析工具
- 以插件形式接入 Pi/Hermes/OpenClaw/DeepSeek Harness，支持 MCP 协议
- 基础行情查询无需 API Key，提供独立 CLI 的 JSON 输出

## 适用场景

- 让 AI 助手读取自选股财报并核对数据来源
- 按市值、PE、营收增速等条件筛选 A 股标的
- 用历史行情回测交易策略并对比买入持有
- 复盘历史交易收益并追踪当初的买入逻辑是否成立

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 找出自选股里值得关注的变化，核对证据，复查当初关注一家公司的理由。支持 Pi、Hermes、OpenClaw 和 DeepSeek Harness。Claude Desktop、Cursor 和 WorkBuddy 可以通过 MCP
> L19: |Pi Agent|`pi install npm:stock-analysis-plugin`|Pi 接入指南|
> L84: - 83 个工具 · 按用途查找工具名和功能说明。支持产业链成本传导与跨市场历史溢价。

## 星数曲线

```mermaid
xychart-beta
    title "Weaxs/stock-analysis-plugin 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 101 --> 127
    line [103, 104, 106, 109, 110, 111, 112, 113, 114, 116, 118, 120, 121, 122, 123, 124, 125]
```

2026-11-28 103 → 2026-12-27 125（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5c4c915027b2` · [字段定义](../../DATASET.md)*
