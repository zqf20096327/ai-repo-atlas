# Xuano47/nofxold

⭐ 15 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Xuano47/nofxold) · 个人维护 · 中文 README

**自托管本地运行的 AI 加密货币合约量化交易系统**

自托管的 AI 量化交易系统，100% 本地运行，用户自带 LLM API（8 个模型槽位，支持主备切换），通过免费公开行情源将市场上下文注入 AI 提示词。风控由代码强制执行：杠杆与单币名义上限、强制交易所止损、保本/ATR 追踪止损、重入冷却等，不依赖 AI 记忆。支持加仓/减仓/移动止损等持仓管理，附带 Dry-Run 无下单测试视图。提供 Windows 便携 exe 与 Docker 一键部署，WebUI 支持 4 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 LLM 模型槽位，支持主备切换与本地压缩以省约 75% token
- 代码强制硬风控：强制止损、自动保本、ATR 吊灯追踪、重入冷却
- 免费公开行情源驱动：订单流、资金费率、期权数据与宏观指标
- Dry-Run 视图验证 AI 决策而不下真实订单

## 适用场景

- 在自有 VPS 上 24/7 运行加密货币合约 AI 交易
- 用自选 LLM API 生成交易决策，代码层风控兜底
- 先通过 Dry-Run 验证策略与提示词再实盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: Self-hosted AI quantitative trading system: runs 100% locally · zero cloud lock-in · bring your own LLM API · code-e
> L112: - **Bring Your Own LLM + ~75% Token Savings**: 8 model slots supporting DeepSeek, OpenAI, Claude, Qwen, local Olla

## 星数曲线

```mermaid
xychart-beta
    title "Xuano47/nofxold 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 16
    line [10, 12, 14, 15, 15]
```

2026-12-25 10 → 2026-12-29 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba8036d7b736` · [字段定义](../../DATASET.md)*
