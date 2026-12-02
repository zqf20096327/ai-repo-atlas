# HKUDS/Vibe-Trading

⭐ 39,397 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**给个人交易者的 LLM 智能体：回测、研究与实盘辅助**

以 Python 包与 CLI/API/MCP 形式提供的个人交易智能体：用户可直接获得策略回测、因子研究（Research Lab/Alpha Zoo）、期权分析（Options Lab）、风险报告（Risk X-Ray）与 Shadow Account 模拟跟踪等产出。关键机制包括统一市场数据网关（多源回退与缓存）、结果溯源到源数据与运行记录、回放式会话（thread.jsonl）、Swarm 子智能体，以及在 macOS/Linux 上以 Seatbelt/bwrap/Landlock 沙箱隔离生成代码；实盘按用户授权限额执行。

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

- 因子回测、walk-forward/Monte Carlo 验证与期权策略比较
- MCP 接口将市场数据与研究工具暴露给外部智能体
- 统一 LLM 网关与目录驱动的多 provider 配置（含 Anthropic/Gemini/Claude CLI）
- 沙箱隔离生成代码并支持会话回放与恢复

## 适用场景

- 回测并比较 A股/美股/欧洲股票等市场的量化策略
- 让交易智能体通过 MCP 读取行情与回测工具
- 在沙箱中研究因子并导出 walk-forward 验证结果

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L9:  📄 Read the Technical Report &nbsp; arXiv: 2611.24845

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 36224 --> 39685
    line [37147, 37227, 37290, 37367, 36512, 37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310, 39397]
```

2026-10-30 37,147 → 2026-12-02 39,397（+2,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `d395985acd07` · [字段定义](../../DATASET.md)*
