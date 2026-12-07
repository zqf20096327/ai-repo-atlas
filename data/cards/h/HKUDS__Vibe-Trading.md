# HKUDS/Vibe-Trading

⭐ 39,751 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：回测、研究与实盘工具的统一入口**

以 Python 包发布的个人交易 Agent 平台，整合市场数据网关、回测引擎、Shadow Account、Research Lab（成本与 walk-forward 研究）、Options Lab 与 Alpha Zoo 因子基准，通过 CLI、REST API、MCP 与 Web 界面交付；Agent 内核以可回放的 thread.jsonl 记录会话，Swarm 任务在 macOS Seatbelt 或 Linux bwrap/Landlock 沙箱中运行，接入约 20 个券商连接器与多个行情数据源。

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

- pip 一条命令安装，提供 CLI、REST API、MCP 与 Web 多种使用方式
- 会话以可回放的 thread.jsonl 保存，支持 fork、压缩与重启恢复
- Swarm 与回测在 OS 沙箱（Seatbelt/bwrap/Landlock）下运行
- 覆盖回测、期权、因子基准与 20 个券商连接器

## 适用场景

- 对策略做历史回测与 walk-forward 验证
- 用 Agent 对话方式研究行情与公司基本面数据
- 通过模拟盘（paper-trade）验证策略后再接入券商

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L63: - **2026-12-02** 🚀 **v0.1.20 released** (Release notes, `pip install -U vibe-trading-ai`): a rebuilt agent kernel —

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 36189 --> 40074
    line [36512, 37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310, 39397, 39486, 39564, 39620, 39707, 39751]
```

2026-11-07 36,512 → 2026-12-07 39,751（+3,239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `8f54d9f91564` · [字段定义](../../DATASET.md)*
