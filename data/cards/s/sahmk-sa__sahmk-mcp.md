# sahmk-sa/sahmk-mcp

⭐ 16 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/sahmk-sa/sahmk-mcp) · [官网](https://sahmk.sa/developers) · 组织维护

**为 Claude/Cursor 等 AI 代理提供沙特股市数据与投资组合的 MCP 服务器**

SAHMK 官方的 MCP 服务器，向 Claude、Cursor 等 AI 代理提供沙特市场实时数据（TASI 与 Nomu）、公司基本面、财务报表、分红、盘口深度与逐笔成交，以及用户的 SAHMK 投资组合读写操作（创建、记账、冲正、持仓对账），共暴露 24 个工具。提供两种接入方式：SAHMK 托管的远程服务器（OAuth 登录）或本地 pip 安装的命令行（需配置 SAHMK_API_KEY 环境变量）。多数高级工具受订阅计划（Starter/Pro）或权限门控限制。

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

- 24 个 MCP 工具覆盖行情、基本面、财务比率、分红、盘口深度与逐笔成交
- 投资组合工具支持创建、交易录入、冲正与按目标持仓对账（含 dry-run 机制）
- 提供托管远程服务器（OAuth）与本地 pip 包两种接入方式
- 标识符解析由 SAHMK API 完成，支持数字代码、阿拉伯语/英语公司名与别名

## 适用场景

- 在 Claude Desktop 或 Cursor 中用自然语言查询沙特股市行情与公司财务
- 通过 AI 助手读取和管理自己的 SAHMK 投资组合与交易记录
- 用 AI 代理对比多只股票的归一化财务指标
- 查询股票历史 OHLCV 与近期成交明细

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: Official SAHMK MCP server. It gives AI agents such as Claude and Cursor live Saudi market data (TASI and Nomu), fund
> L18: Both expose the same 24 tools over the same data, and your plan decides what each tool returns either way. To use t

## 星数曲线

```mermaid
xychart-beta
    title "sahmk-sa/sahmk-mcp 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5275bd4ee836` · [字段定义](../../DATASET.md)*
