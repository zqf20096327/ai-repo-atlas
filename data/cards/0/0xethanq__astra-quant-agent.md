# 0xethanq/astra-quant-agent

⭐ 436 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://okx.astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约交易终端：AI 交易模型审查、风控与只读面板**

面向 OKX 永续合约的自托管交易系统，由三个部分构成：定时评估持仓的交易模型（可选多席位 council）、校验入场/止损/止盈价格、杠杆、敞口与日内亏损的执行层，以及用于核对决策、订单与成交的 Admin Agent。提供只读公共面板与 Docker Compose 自部署两条路径；Agent 对话不能直接下单，新安装默认暂停入场，执行为 fail-closed。技术栈为 FastAPI 后端与 Vue 3 前端，需要 Docker、Compose v2 与宿主机 Python 3.14 运行安装向导。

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

- Admin Agent 核对持仓、模型调用、决策与版本差异，但不能直接开平仓
- 执行层强制检查入场顺序、止损止盈、杠杆、敞口与日内亏损
- 5 视图 Strategy Center 支持克隆策略版本、零 token 预检与影子评估
- 只读公共面板无需 API key 即可浏览 AI 决策与交易台账

## 适用场景

- 自托管部署后追踪 AI 交易信号、风控拦截与订单执行全过程
- 通过回放对比不同决策周期对订单与模型成本的影响
- 无需接入交易所账户先浏览公共面板了解风控与复盘逻辑

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: AstraQuant is a self-hosted system for OKX perpetual futures. A trading model evaluates the portfolio on a schedule,
> L148: For interactive exchange queries or order execution inside **Claude Code**, **Cursor**, **Codex**, or **Windsurf**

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8380f63740ce` · [字段定义](../../DATASET.md)*
