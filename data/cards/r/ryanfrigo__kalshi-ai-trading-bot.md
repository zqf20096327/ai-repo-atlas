# ryanfrigo/kalshi-ai-trading-bot

⭐ 683 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot) · 个人维护

**Kalshi 预测市场交易机器人及自建交易机器人的工具箱**

面向 Kalshi 预测市场的交易机器人与工具集合：提供异步 REST 客户端、WebSocket 流、带 kill switch 的风险治理器、受控下单、SQLite 纸面交易、Brier/log loss 边际测量、CLI 与暴露 11 个工具的 MCP 服务器。自带两种运行模式（LLM 方向性策略与纯数学 NO-side 策略），默认以 paper/dry-run 启动；自定义机器人只需在其上写一个 decide 函数。通过一条 shell 脚本或 git checkout 安装。README 声明不保证任何内置策略盈利。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 风险治理器：日亏损 5%、回撤 15% 上限与手动 halt 文件，所有下单路径统一检查
- MCP 服务器向 Claude Desktop/Code 暴露 11 个工具，交易类工具默认 dry-run 需确认
- 边际测量：Brier score、log loss、校准与 Edge Policy 事前门槛
- 约 3,700 个测试，无需凭据即可在 1 分钟内运行

## 适用场景

- 在 Kalshi 上以纸面模式先验证自己的交易规则再小额实盘
- 通过 MCP 让 Claude 类 agent 按受控流程执行交易
- 回放捕获快照回测自定义策略文件
- 用自己的结算记录测量模型概率相对盘口的边际

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L14: The bot ships with 2 run modes, an LLM directional strategy and a maths-only NO-side strategy, and both start in pa
> L164: The MCP server exposes the same tools to Claude Desktop, Claude Code or any other MCP client. It runs on your mach

## 星数曲线

```mermaid
xychart-beta
    title "ryanfrigo/kalshi-ai-trading-bot 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20"]
    y-axis "stars" 658 --> 685
    line [660, 662, 664, 665, 666, 667, 666, 667, 668, 672, 673, 675, 677, 678, 682, 683]
```

2026-11-21 660 → 2026-12-20 683（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `e9618eb5117e` · [字段定义](../../DATASET.md)*
