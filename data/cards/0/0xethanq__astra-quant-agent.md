# 0xethanq/astra-quant-agent

⭐ 432 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://astraquant.top) · 个人维护 · 中文 README

**自托管 OKX 永续合约的多模型量化决策与执行系统**

自托管的 OKX USDT 永续合约算法交易与运维系统：确定性 Python 微观结构分析与硬性风控闸门（32 项参数）配合可配置的多席位 LLM 议事会（Macro/Tech/Risk/CIO），每个席位可绑定不同模型并可回退到单一主模型。前端为 Vue 3 工作站，后端为 FastAPI 控制面；含 AI 助手（只读工具+配置 Diff 提案+一键回滚）、交易后归因引擎与经验规则回注。DEMO/LIVE 账户强制隔离。Docker Compose 部署，首次访问初始化管理员账户。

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

- 多席位 LLM 议事会，支持逐席位模型绑定与单模型回退
- 32 项确定性风控闸门与 DEMO/LIVE 加密密钥隔离
- AI 助手产出配置 Diff 提案卡，附带策略快照与一键回滚
- 交易后自动归因，经验规则可回注提示词

## 适用场景

- 自托管运行 OKX 永续合约的量化交易决策与执行
- 通过对话式 AI 助手查看仓位、风控冲突与运行日志
- 在模拟 DEMO 账户先行验证策略再接入实盘

## 场景标签

`金融量化` `多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L17: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L62:  - **Model Council**: Enable or bypass multi-seat deliberation (`Macro`, `Tech`, `Risk`, `CIO`) with per-seat model

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 416 --> 434
    line [417, 421, 422, 423, 424, 425, 426, 427, 429, 430, 431, 432, 433, 432, 432]
```

2026-11-12 417 → 2026-12-11 432（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `396000c2eae2` · [字段定义](../../DATASET.md)*
