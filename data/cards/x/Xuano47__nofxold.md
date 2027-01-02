# Xuano47/nofxold

⭐ 18 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Xuano47/nofxold) · 个人维护 · 中文 README

**自托管 AI 加密货币合约交易系统，本地运行自带风控**

自托管的加密货币合约交易系统，通过 LLM 生成交易决策，配合代码层强制风控（杠杆与单币名义上限、强制交易所止损、保本/ATR 移动止损、重入冷却）。支持 Binance、OKX、Gate、Bitget、Hyperliquid 五所执行；行情与宏观上下文来自免费公开 API，无需付费数据订阅。提供 Windows 可执行文件、Docker 一键脚本与源码部署；AGPL-3.0，作者声明实盘有风险且不适合高频与被操纵的 Meme 币。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个模型槽位，支持 DeepSeek/OpenAI/Claude/Qwen 及本地 Ollama/vLLM，含主备切换
- 代码强制风控：杠杆/单币上限、强制止损、自动保本与 ATR 吊灯移动止损、重入冷却
- Dry-Run 测试视图可在不下单的情况下验证实盘 prompt 与 AI 决策
- 无密钥行情情报：订单流、资金费率、清算、期权与宏观指标均来自免费公开 API

## 适用场景

- 7x24 VPS 上自托管运行加密合约 AI 交易员
- 在 Dry-Run 模式下观察 AI 基于实时行情的决策再决定是否实盘
- 多交易所账户的仓位管理与增量同步

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L112: - **Bring Your Own LLM + ~75% Token Savings**: 8 model slots supporting DeepSeek, OpenAI, Claude, Qwen, local Olla
> L116: - **Code-Enforced Hard Risk Controls**: Interlocked leverage & single-coin notional caps, mandatory exchange stop-
> L5: **This is an AI trading system: most of the time I think AI is smarter than I am — give them the same information an

## 星数曲线

```mermaid
xychart-beta
    title "Xuano47/nofxold 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 19
    line [10, 12, 14, 15, 16, 18, 18]
```

2026-12-25 10 → 2027-01-02 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `50cef02b22e4` · [字段定义](../../DATASET.md)*
