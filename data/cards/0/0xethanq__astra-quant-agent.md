# 0xethanq/astra-quant-agent

⭐ 438 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管的 OKX 永续合约交易终端，AI 审核信号并执行**

自托管交易终端，覆盖 OKX V5 永续合约：用户定义交易设置与风险限制，AI 可批准、降险或否决候选信号，通过只读仪表盘跟踪从信号到成交的全过程。核心机制包括 8 标签页策略配置（回放回测、样本外检验、Shadow Runner）、62 项风险参数与冲突检查、可选的多席位 Model Council 审查、交易后自动复盘。支持 Docker Compose 部署，另有 Gate V4 与 Binance 版独立仓库。未配置完整 API key 时执行保持 fail-closed，新安装默认暂停开仓。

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

- AI 审核交易候选：批准、降低风险或否决，审批后仍有过时 K 线与报价偏移取消机制
- 8 标签页策略配置：历史回放、样本外检验（Deflated Sharpe、CSCV PBO）、Shadow Runner 与每日实盘-回放一致性审计
- Model Council 多席位审查（Macro/Tech/Risk/CIO），每席位绑定模型并可回退主模型
- 62 项风险参数、风险预设与相关系数调整的开放风险上限

## 适用场景

- 在自有服务器上自托管 OKX 永续合约策略终端
- 跟踪候选信号从 AI 审批到成交、费用记录的全流程
- 部署前先通过只读公共站点查看 UI、风控拦截与回放/复盘页面
- 对策略进行回测回放与样本外稳健性检验

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: A self-hosted terminal for OKX perpetuals. Define the setup and risk limits, let AI review candidates, and inspect w
> L98: |LLM credentials|OpenAI-compatible `LLM_API_KEY` (wizard presets: DeepSeek / OpenRouter / OpenAI / SiliconFlow / Cu

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 18 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 425 --> 439
    line [426, 427, 429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 438]
```

2026-11-29 426 → 2026-12-28 438（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `432a1bed652d` · [字段定义](../../DATASET.md)*
