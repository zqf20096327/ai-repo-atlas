# chainstacklabs/pumpfun-cli

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/chainstacklabs/pumpfun-cli) · 组织维护

**在 pump.fun/Raydium LaunchLab 交易与发币的命令行工具**

Chainstack Labs 维护的无状态 Solana 交易 CLI：在 pump.fun 与 letsbonk.fun、StonkFun 等 LaunchLab 的 bonding curve 上买卖，跟踪毕业币进入 PumpSwap 与 Raydium CPMM，并可发行代币。每个命令支持 --json 输出，供脚本与 AI agent 调用。钱包以 AES-256-GCM 加密存储，交易经用户自己的 RPC 节点发送，支持 --dry-run 预览。README 声明仅用于学习目的，不可用于生产，交易花费真实资金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 bonding curve、PumpSwap、Raydium CPMM 的买卖与发币
- 所有命令支持 JSON 输出，供脚本与 AI agent 使用
- 钱包加密存储（AES-256-GCM + scrypt），私钥不进日志
- 支持 --dry-run 预览与交易上链状态回报

## 适用场景

- 在 pump.fun 和 LaunchLab 上按命令行买卖代币
- 发行新代币并在同一交易中完成首笔买入
- 让脚本或 AI agent 通过 JSON 输出自动化交易流程

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: A stateless command-line tool for trading on **pump.fun** and on **letsbonk.fun**, **StonkFun** and every other lau
> L13: It is distilled from pumpfun-bonkfun-bot and works on macOS, Linux and Windows through WSL; native Windows is not t

## 星数曲线

```mermaid
xychart-beta
    title "chainstacklabs/pumpfun-cli 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-12-02 24 → 2026-12-31 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b2349c4915de` · [字段定义](../../DATASET.md)*
