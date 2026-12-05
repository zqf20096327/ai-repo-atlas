# 0xethanq/astra-quant-agent

⭐ 431 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/0xethanq/astra-quant-agent) · [官网](https://astraquant.top) · 个人维护 · 中文 README

**自托管的 OKX 永续合约 AI 量化决策与执行系统**

面向 OKX USDT 本位永续（V5 API）的自托管算法交易与运营系统：Python 微观结构分析与 32 项确定性风控闸门执行硬性约束，LLM 多席位议事（Macro/Tech/Risk/CIO）提供可配置、可旁路的推理层；配备实时行情工作站（K 线、持仓遥测、AI 决策时间线、CoT 审计、交易台账）与管理控制台（配置 diff 提案、策略快照、一键回滚）。提供 Docker Compose 部署与本地开发两种运行方式，DEMO/LIVE 账户加密隔离。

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

- 多席位 LLM 议事（Model Council）支持逐席位绑定模型并可回落单模型
- 32 项确定性物理风控闸门与 DEMO/LIVE 加密隔离
- 配置变更以 Diff 提案卡片呈现，含应用前策略快照与一键回滚
- 交易后自动归因并将经验规则注入后续 prompt

## 适用场景

- 自托管运行 OKX 永续合约的量化交易与风控
- 通过对话式 AI 助手查询持仓、漏斗与运行日志
- 在模拟 DEMO 账户先行验证策略再切换实盘

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: **AstraQuant** is a self-hosted algorithmic trading and operations system built natively for **OKX USDT-Margined Pe
> L62:  - **Model Council**: Enable or bypass multi-seat deliberation (`Macro`, `Tech`, `Risk`, `CIO`) with per-seat model
> L99: - Configure an LLM provider in `/admin/llm` and OKX V5 DEMO API credentials in `/admin/security`.

## 星数曲线

```mermaid
xychart-beta
    title "0xethanq/astra-quant-agent 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 393 --> 434
    line [408, 396, 412, 415, 416, 417, 421, 422, 423, 424, 425, 426, 427, 429, 430, 431, 431]
```

2026-11-02 408 → 2026-12-05 431（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `4c86eea17113` · [字段定义](../../DATASET.md)*
