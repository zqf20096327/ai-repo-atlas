# HKUDS/Vibe-Trading

⭐ 39,707 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：回测、研报与多市场交易工具**

Vibe-Trading 是面向个人交易者的 Python 交易 Agent 平台，通过 pip 安装后提供 CLI、REST API、Web 界面与 MCP 接口。功能覆盖回测（多市场股票与加密数据源）、Shadow Account 模拟账户、Research Lab 的 walk-forward 与成本研究、Options Lab 期权策略比较，以及通过约 20 个券商连接器接入实盘/模拟交易。Agent 内核支持可回放会话、上下文压缩与沙箱隔离执行生成的代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 13,180 位贡献者
- 涨星:近 1 天 **+87**(自 20261016 起算)
- 安装:pypi 包 `vibe-trading-ai` 月下载 6,681
- 平台:— · 协议:MCP

## 能力要点

- 一套工具覆盖回测、研究、期权分析与券商连接（第 20 个连接器为 OpenAlgo 只读接入）
- 可回放的 thread.jsonl 会话内核，支持 fork、压缩与重启恢复
- 生成代码在 OS 沙箱（Seatbelt/bwrap/Landlock）下运行
- 多市场数据源：Yahoo、Sina、CCXT、SEC EDGAR 等

## 适用场景

- 对股票与加密策略做历史回测与 walk-forward 验证
- 通过自然语言对话完成研究与交易分析
- 用 Shadow Account 做模拟交易后再接入券商实盘

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L47:  pip install vibe-trading-ai

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 36193 --> 40026
    line [36512, 37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310, 39397, 39486, 39564, 39620, 39707]
```

2026-11-06 36,512 → 2026-12-06 39,707（+3,195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f74b480f3f16` · [字段定义](../../DATASET.md)*
