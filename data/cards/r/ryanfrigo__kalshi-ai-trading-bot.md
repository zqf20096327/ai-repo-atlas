# ryanfrigo/kalshi-ai-trading-bot

⭐ 690 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ryanfrigo/kalshi-ai-trading-bot) · 个人维护

**面向预测市场交易者的 Kalshi 交易机器人与策略构建工具包**

提供 Kalshi 预测市场的 Python 交易工具集：REST 与 WebSocket 客户端、风险调控器（日损失与回撤上限、手动停机文件）、带护栏的下单封装、纸面交易（SQLite 记录并按真实结算）、边际度量（Brier 分数、对数损失、校准）与 CLI。附带的机器人包含 LLM 方向性策略、NO 侧纯数学策略与做市策略；MCP 服务器向 Claude 等 MCP 客户端暴露 11 个工具，其中交易类工具默认 dry-run 需确认。README 声明 AI 为可选。macOS/Linux 提供一键安装脚本，Windows 需 WSL、Railway 或 git checkout。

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

- 风险调控器：默认日损失 5%、回撤 15% 上限，手动停机文件可全局阻断
- 纸面交易与边际度量：结算后用 Brier 分数、对数损失、校准评估策略
- MCP 服务器暴露 11 个工具，交易工具默认 dry-run 需 confirm
- demo 模式无需账号、密钥或安装依赖即可运行

## 适用场景

- 在真实下单前用纸面交易与回测检验自己的预测市场策略
- 为 Kalshi 账户设置日损失与回撤护栏后再接入自动交易
- 通过 MCP 客户端以代理方式执行扫描、研究与下单流程
- 用 Brier 分数与校准分析衡量自己的概率预测质量

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: Build a Kalshi strategy in Python. Compare it with a baseline, inspect fills and fees, then paper trade it. AI is op
> L58: |MCP server|11 tools for Claude or any MCP client; the 2 that trade are dry-run until confirmed|`kalshi_toolbox/mcp
> L60: |Shipped bot|LLM directional, NO-side "safe compounder", market making|`kalshi_toolbox/strategies/`, `kalshi_toolbo

## 星数曲线

```mermaid
xychart-beta
    title "ryanfrigo/kalshi-ai-trading-bot 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 660 --> 691
    line [662, 664, 665, 666, 667, 666, 667, 668, 672, 673, 675, 677, 678, 682, 683, 684, 688, 689, 689]
```

2026-11-25 662 → 2026-12-24 689（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `29914bf70de0` · [字段定义](../../DATASET.md)*
