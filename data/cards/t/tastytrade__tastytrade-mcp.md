# tastytrade/tastytrade-mcp

⭐ 47 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/tastytrade/tastytrade-mcp) · [官网](https://developer.tastytrade.com/) · 组织维护

**让 LLM agent 通过 MCP 访问 tastytrade 券商 API 的服务器**

基于 Model Context Protocol 的服务器，通过 stdio 以子进程方式被 MCP 客户端启动，向 LLM agent 暴露 tastytrade API 的行情、期权链、余额、持仓、交易记录、自选列表与下单功能；提供五个 dry-run 途径与下单途径，可通过 TASTYTRADE_READ_ONLY 关闭全部 14 个写入工具，并以下单金额上限、代理检测等配置控制风险。默认连接生产环境，沙箱环境不提供行情数据。需 Node.js 22+ 与 OAuth 凭据，仅支持 clone 后本地构建，未发布到 npm 或镜像仓库。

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

- MCP over stdio 服务器，暴露行情、持仓、余额与下单工具
- 全部下单途径与 dry-run 结果带 environment 标记
- TASTYTRADE_READ_ONLY=1 可拒绝全部 14 个写入工具
- 启动横幅、MCP instructions、订单结果三处声明当前环境

## 适用场景

- 让 Claude Desktop 等 MCP 客户端查询券商账户余额与持仓
- 以 dry-run 模式让 agent 验证订单再实际提交
- 在只读模式下让 agent 浏览行情与交易记录

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: A Model Context Protocol server for the
> L169: The server speaks MCP over stdio: a client launches it as a subprocess, talks

## 星数曲线

```mermaid
xychart-beta
    title "tastytrade/tastytrade-mcp 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 35 --> 48
    line [36, 37, 38, 39, 40, 41, 42, 43, 45, 46, 47, 47]
```

2026-11-19 36 → 2026-12-18 47（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d81fa0dbcb62` · [字段定义](../../DATASET.md)*
