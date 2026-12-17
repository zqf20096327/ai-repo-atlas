# 0xethanq/astra-quant-agent

⭐ 434 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护

**自托管的 OKX V5 永续合约 AI 量化决策与执行终端**

面向 OKX USDT 本位永续合约的自托管算法交易系统：后端 FastAPI、前端 Vue 3，提供实时权益与保证金遥测、K 线图叠加入场/止损/两段止盈、AI 决策时间线与思维链审计、交易账本。管理面含对话式 AI 助手（只读诊断、Key-Value Diff 提案、应用前策略快照与一键回滚）、6 页签策略配置（多 Playbook 路由、62 条 fail-closed 风险闸门、模型议会、模块化提示词）、回测工作台（Deflated Sharpe、CSCV PBO、Shadow Runner）。LLM 推理为可选项，另有确定性 quant_pure 路径。通过 Docker Compose 部署，需配置 OKX V5 API 凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 62 条 fail-closed 风险闸门，demo 与 live 模式共享
- AI 配置变更以 Key-Value Diff 提案交付，带应用前快照与一键回滚
- 回测工作台含 Deflated Sharpe、CSCV PBO、周块 bootstrap 置信区间等抗过拟合评估
- 独立的单交易所版本：OKX V5、Gate V4、Binance USDⓈ-M

## 适用场景

- 自托管运行 OKX 永续合约的量化策略与风控
- 回测并审计策略的过拟合风险后再实盘
- 通过对话式助手检查持仓、决策链路与运行日志

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L38:  - **Risk & Orders**: Risk presets (`conservative`, `balanced`, `aggressive`), `limit` / `market` / `smart` hybrid 

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 421 --> 436
    line [422, 423, 424, 425, 426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435]
```

2026-11-18 422 → 2026-12-17 435（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `36712140eca6` · [字段定义](../../DATASET.md)*
