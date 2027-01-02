# chainstacklabs/pumpfun-cli

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/chainstacklabs/pumpfun-cli) · 组织维护

**给交易者、脚本和 AI agent 的 pump.fun/LaunchLab 交易 CLI**

Solana 链上交易命令行工具：在 pump.fun 与 Raydium LaunchLab（letsbonk.fun、StonkFun 等）bonding curve 上买入卖出，跟踪毕业币进入 PumpSwap 与 Raydium CPMM，并支持发行 pump.fun 代币。交易走用户自备的 RPC 节点，钱包本地加密存储；每个命令可输出 JSON，面向人类、脚本与 AI agent。README 明确声明仅供学习用途，非生产就绪，每次交易花费真实资金，可用 --dry-run 预览。安装依赖 uv 与 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 pump.fun 与 Raydium LaunchLab bonding curve 上买卖，跟踪毕业币进入 PumpSwap/CPMM
- 支持发行代币（launch），--buy 可在同一交易中创建并首购
- 每个命令支持 --json 输出，管道输出时自动启用
- 钱包 AES-256-GCM 加密存储，交易通过用户自己的 RPC 端点发送

## 适用场景

- 用命令行或脚本在 pump.fun/letsbonk.fun 上买入卖出代币
- 发行新的 pump.fun 代币并同交易买入
- 让 AI agent 通过 JSON 输出调用链上交易功能
- 用 --dry-run 预览交易后再真实发送

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: A stateless command-line tool for trading on **pump.fun** and on **letsbonk.fun**, **StonkFun** and every other lau
> L17: > - **pumpclaw** — agent skill that lets AI agents operate this CLI.
> L164: Every node provider has its own limits — method availability, requests per second, plan-specific caps. Consult you

## 星数曲线

```mermaid
xychart-beta
    title "chainstacklabs/pumpfun-cli 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 23 --> 29
    line [24, 25, 26, 27, 28, 28]
```

2026-12-04 24 → 2027-01-02 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ffbb66a49a46` · [字段定义](../../DATASET.md)*
