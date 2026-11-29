# HKUDS/Vibe-Trading

⭐ 39,182 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护

**个人量化交易 Agent：回测、研究分析与模拟/实盘管理**

以 pip 包分发的个人交易 Agent，功能覆盖因子研究、历史回测、期权与组合风险分析（Options Lab、Risk X-Ray、Research Lab）、Shadow Account 模拟跟踪以及经用户授权限制的实盘交易。关键机制包括：结果溯源到源数据与运行记录、研究修订保留、Swarm 多 Agent 子回合与可回放会话（thread.jsonl）、沙箱执行（Seatbelt/bwrap/Landlock）、统一行情网关与 LLM 网关。支持多市场日线回测（美/欧/亚股与加密货币），桌面版带签名更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 13,180 位贡献者
- 涨星:近 1 天 **+87**(自 20261016 起算)
- 安装:pypi 包 `vibe-trading-ai` 月下载 6,681
- 平台:— · 协议:MCP

## 能力要点

- 回测、走步验证与 Monte Carlo 校验等研究工具链
- Swarm 多 Agent 与可回放会话，代码在 OS 沙箱中运行
- 统一行情数据网关与 LLM 网关，目录驱动的 provider 配置
- Shadow Account 模拟账户与用户授权的实盘交易限制

## 适用场景

- 对股票、ETF、加密货币策略做历史回测与参数验证
- 用多 Agent 协作生成交易研究报告并溯源数据
- 通过模拟账户跟踪策略表现后再申请实盘授权
- 用期权 Lab 比较多个期权策略的收益结构

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L51: - **2026-11-28** 🛠️ **A rebuilt agent kernel and safer replayable sessions** — Vibe-Trading now separates a generic

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 36245 --> 39449
    line [36751, 36858, 37026, 37147, 37227, 37290, 37367, 36512, 37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182]
```

2026-10-27 36,751 → 2026-11-29 39,182（+2,431）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `c31aac1d3126` · [字段定义](../../DATASET.md)*
