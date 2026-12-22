# ryanfrigo/kalshi-ai-trading-bot

⭐ 688 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot) · 个人维护

**Kalshi 预测市场交易机器人与自建工具箱**

面向 Kalshi 预测市场的 Python 交易机器人与工具集：REST/WebSocket 客户端、风险治理器（日亏损/回撤限额、手动停机文件）、守卫下单、SQLite 纸面交易、Brier/对数损失等优势度量、CLI 与 MCP 服务器。内置 LLM 方向、NO 侧复利、做市三种策略；README 明确 AI 为可选，无模型无账户也可跑 demo 与回测。提供一行脚本安装（macOS/Linux）与 git 源码部署，Windows 需 WSL。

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

- 风险治理器：日亏 5%/回撤 15% 默认限额与手动停机文件
- 守卫下单链：治理器+Edge Policy+价格校验+仓位上限后记账
- MCP 服务器提供 11 个工具给 Claude 或任意 MCP 客户端，交易类默认干跑
- 纸面交易+Brier/log loss/校准的优势度量与 Edge Policy 推导

## 适用场景

- 在 Kalshi 上以纸面模式验证自己的定价策略
- 通过 Claude 桌面端/Code 用自然语言驱动受风控的交易流程
- 回测自定义策略并度量自身预测校准度

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: Build a Kalshi strategy in Python. Compare it with a baseline, inspect fills and fees, then paper trade it. AI is op
> L58: |MCP server|11 tools for Claude or any MCP client; the 2 that trade are dry-run until confirmed|`kalshi_toolbox/mcp

## 星数曲线

```mermaid
xychart-beta
    title "ryanfrigo/kalshi-ai-trading-bot 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 660 --> 690
    line [662, 664, 665, 666, 667, 666, 667, 668, 672, 673, 675, 677, 678, 682, 683, 684, 688]
```

2026-11-23 662 → 2026-12-22 688（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `33fa87b24c44` · [字段定义](../../DATASET.md)*
