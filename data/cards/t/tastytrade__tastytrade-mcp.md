# tastytrade/tastytrade-mcp

⭐ 47 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/tastytrade/tastytrade-mcp) · [官网](https://developer.tastytrade.com/) · 组织维护

**连接 tastytrade API 的 MCP server：为 LLM agent 提供行情与下单**

面向 tastytrade 开放 API 的 Model Context Protocol server，通过 stdio 向 LLM agent 暴露行情、期权链、余额、持仓、交易记录、自选清单与下单入口；下单提供 dry-run 路径，支持 sandbox/production 环境切换与只读模式（withhold 全部写入工具），并在启动 banner、MCP instructions 与订单结果中标注当前环境。要求 Node.js 22+ 与 tastytrade OAuth 凭据；未发布到 npm，仅支持 clone 构建，容器需本地用自带 Dockerfile 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP over stdio，暴露行情/期权链/余额/持仓/交易/下单等工具
- dry-run 门控下单与 TASTYTRADE_READ_ONLY 只读模式
- 环境三处声明：stderr banner、MCP instructions、订单结果 environment 字段
- 支持 Claude Desktop/Claude Code 等多种 MCP 客户端配置示例

## 适用场景

- 让 Claude 等 MCP 客户端查询真实账户余额与持仓
- 以 dry-run 或只读模式让 agent 试算订单而不动真实资金
- 接入 tastytrade sandbox 做无真实资金的测试流程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A Model Context Protocol server for the
> L169: The server speaks MCP over stdio: a client launches it as a subprocess, talks

## 星数曲线

```mermaid
xychart-beta
    title "tastytrade/tastytrade-mcp 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17"]
    y-axis "stars" 35 --> 48
    line [37, 36, 37, 38, 39, 40, 41, 42, 43, 45, 46, 47, 47]
```

2026-11-18 37 → 2026-12-17 47（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `9b96453fee92` · [字段定义](../../DATASET.md)*
