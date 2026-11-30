# HKUDS/Vibe-Trading

⭐ 39,310 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：回测、期权分析与实盘限额交易**

以 Python 包与 CLI/Web/桌面形态提供的个人交易 Agent：通过自然语言驱动的多 Agent（Swarm）执行市场数据获取、回测、walk-forward 验证、期权策略比较、风险分析（Risk X-Ray）与模拟盘（Shadow Account/paper trading）；回测覆盖 A 股、美股、台湾、韩国、越南等市场，市场数据经统一本地网关聚合多来源。技术报告发布于 arXiv。实盘交易受用户授权限额约束，生成的代码在 OS 沙箱（Seatbelt/bwrap/Landlock）中运行。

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

- 多 Agent（Swarm）架构，支持子 Agent、会话持久化与重放
- 回测与研究工作流：walk-forward、Monte Carlo、外部基准、因子库（Alpha Zoo）
- 统一市场数据网关与 LLM 网关，多 provider 目录化配置
- OS 级沙箱隔离生成代码，实盘受用户授权限额约束

## 适用场景

- 用自然语言驱动回测与因子研究
- 期权策略计算与多方案比较导出
- 模拟盘演练交易策略后再申请实盘授权

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L86: - **2026-11-19** 📄 **Technical report published** — The report describes how Vibe-Trading traces results to source 

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 36233 --> 39589
    line [36858, 37026, 37147, 37227, 37290, 37367, 36512, 37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310]
```

2026-10-28 36,858 → 2026-11-30 39,310（+2,452）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b66eab32fed5` · [字段定义](../../DATASET.md)*
