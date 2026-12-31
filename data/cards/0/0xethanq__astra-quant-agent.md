# 0xethanq/astra-quant-agent

⭐ 436 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约交易终端：AI 审核信号并风控执行**

面向量化交易者的自托管终端，覆盖 OKX 永续合约流程：定义策略设置与风控限额后，由 LLM 审核候选信号（批准/降低风险/否决），经风险检查后路由到交易所，全程在只读仪表盘上可追踪。提供 FastAPI 后端与 Vue 3 前端，Docker Compose 部署；含 8 标签策略配置、多席位 Model Council 审核、62 项风控参数、回测与影子运行、交易后复盘。另提供无需部署的公开只读站点。新装默认暂停开仓，OKX 凭证仅限读+合约交易权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 审核候选信号：批准/降低风险/否决，附决策记录与拒绝原因追踪
- Model Council 多席位审核（Macro/Tech/Risk/CIO），每席位绑定模型并可回退主模型
- 62 项风控参数与冲突检查，新装默认暂停开仓，API Key 仅限读+交易权限
- 本地历史回放、样本外检验（Deflated Sharpe、CSCV PBO）与实盘-回放一致性审计

## 适用场景

- 自托管运行 OKX 永续合约策略并让 AI 参与信号审核
- 在只读公开仪表盘上追踪信号到成交的全过程
- 对策略做回测、样本外检验与影子运行后再实盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: A self-hosted terminal for OKX perpetuals. Define the setup and risk limits, let AI review candidates, and inspect w
> L27: Take **VWAP reclaim**. The 4h trend sets the direction. A 15m close back across the volume-weighted average on elev
> L42: 1. **AI Assistant (`/admin/agent`)**: Inspects live positions, recent order-funnel rejections, operational insights

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 428 --> 439
    line [429, 430, 431, 432, 433, 432, 433, 434, 435, 434, 433, 434, 436, 437, 438, 436, 436]
```

2026-12-02 429 → 2026-12-31 436（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `af749b166edb` · [字段定义](../../DATASET.md)*
