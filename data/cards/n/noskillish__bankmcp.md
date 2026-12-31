# noskillish/bankmcp

⭐ 362 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/noskillish/bankmcp) · [官网](https://bankmcp.dk/) · 个人维护

**自托管只读 MCP 服务器：让 AI 读取自己的银行账户**

通过 npm 包 `bankmcp` 提供的自托管 MCP 服务器，经 Enable Banking 的 PSD2 API 连接 2,700+ 家欧洲银行，将余额、交易等只读工具暴露给任意 MCP 客户端。服务器本身不存储余额与交易，不发遥测，OAuth 2.1 单用户登录。本地用 Claude Code/Claude Desktop/Cursor 的 stdio 方式运行，也可部署到 Railway/Fly.io/Render/Docker 供 claude.ai 或手机使用。支持余额与交易查询、月度汇总、webhook 余额/支付监控（watches）等；本地模型路径经 `npm run chat` 桥接 Ollama，标注为实验性。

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

- 经 Enable Banking PSD2 API 聚合 2,700+ 家欧洲银行，只读访问
- 提供 8 组 MCP 工具与 6 个提示（connect-bank、monthly-summary 等），全部只读
- watches 规则引擎在服务端运行，webhook 通知，账户检查每日不超过四次（PSD2 限制）
- 完整 OAuth 2.1 单用户授权服务器，令牌哈希存储，多次失败锁定

## 适用场景

- 在 Claude/ChatGPT 等助手里问答自己的银行账户余额与交易
- 监控订阅支出、生成月度收支汇总与预算
- 设置余额/支付到账的 webhook 提醒
- 用本地 Ollama 模型查询账户，避免数据发给云端供应商

## 场景标签

`数据分析` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L8: European banks in one PSD2 API, and exposes them to any MCP client as a
> L171: Other MCP clients (ChatGPT, Mistral Le Chat, Cursor, VS Code) work the same

## 星数曲线

```mermaid
xychart-beta
    title "noskillish/bankmcp 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 334 --> 364
    line [336, 338, 343, 346, 347, 346, 348, 350, 352, 355, 357, 358, 360, 362]
```

2026-12-01 336 → 2026-12-31 362（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15850d342cc0` · [字段定义](../../DATASET.md)*
