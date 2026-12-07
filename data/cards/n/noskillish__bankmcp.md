# noskillish/bankmcp

⭐ 346 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/noskillish/bankmcp) · [官网](https://bankmcp.dk/) · 个人维护

**自托管只读 MCP 服务器：让 AI 助手读取你的银行账户**

通过 npm 分发的 MCP 服务器，经 Enable Banking 的 PSD2 API 连接 2700+ 家欧洲银行，向任意 MCP 客户端暴露只读银行工具：查询余额、搜索交易、月度汇总、账户标签、带 webhook 通知的余额/付款监控规则，以及 IBAN 归属证明（默认关闭）。支持本机 stdio 运行或 Docker 部署到容器主机（Railway/Fly.io/Render），内置 OAuth 2.1 单用户登录，不存储余额与交易，不发送遥测。生产环境依赖 Enable Banking 账户及其受限模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个只读工具：余额、交易、月度汇总、订阅审计等
- 服务端 Watches 规则监控并发送 webhook 通知
- 本地模式（npx）与容器部署（ghcr.io 镜像）双路径
- npm run chat 可桥接 Ollama 本地模型使用同一套工具

## 适用场景

- 在 Claude/ChatGPT 等助手里直接查询账户余额和交易
- 监控大额支出或余额低于阈值并收到通知
- 用本地模型查询银行数据，避免数据经过 AI 厂商

## 场景标签

 · 领域:金融/个人理财工具

## 证据(README 行号)

> L5: BankMCP™ is not a bank. It is a small open-source server you host yourself
> L8: European banks in one PSD2 API, and exposes them to any MCP client as a
> L173: with Claude, Claude Code and Ollama; the others follow the same standard.

## 星数曲线

```mermaid
xychart-beta
    title "noskillish/bankmcp 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 286 --> 351
    line [291, 310, 315, 320, 322, 323, 324, 326, 327, 328, 333, 334, 335, 336, 338, 343, 346, 346]
```

2026-11-07 291 → 2026-12-07 346（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9186ba6720d6` · [字段定义](../../DATASET.md)*
