# HKUDS/Vibe-Trading

⭐ 39,796 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：回测、研究与模拟交易一体化平台**

以 Python 包形式发布的个人交易 Agent 平台：内置 87 个可加载的分析技能（财报、SEC 文件、宏观、衍生品等），提供回测、Shadow Account、Research Lab 走前验证、Options Lab 与 Paper-trade 模拟交易；Agent 会话以可重放的 thread.jsonl 持久化，Swarm 任务在 OS 级沙箱（Seatbelt/bwrap/Landlock）下运行生成代码。支持 Web UI、CLI、REST API 与 MCP 接入，覆盖美股、A股、港股、台股、加密货币与 NIFTY 100 等市场，带 20 个券商只读连接器。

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

- 87 个可加载交易分析技能，小上下文时按描述裁剪提示词
- 会话为可重放/可分叉/可压缩的 thread.jsonl，支持排队输入
- Swarm 与回测在 Seatbelt/bwrap/Landlock 沙箱中运行
- REST API、CLI、Web UI 与 MCP 多种接入方式，20 个券商只读连接器

## 适用场景

- 对股票与加密货币策略做历史回测与走前验证
- 让 Agent 读取财报与 SEC 文件并产出分析报告
- 用 Paper-trade 模拟复盘交易执行
- 通过 MCP 把交易能力接入自己的 Agent 工作流

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Vibe-Trading: Your Personal Trading Agent
> L65: - **2026-12-02** 🚀 **v0.1.20 released** (Release notes, `pip install -U vibe-trading-ai`): a rebuilt agent kernel —
> L79: - **2026-11-28** 🛠️ **A rebuilt agent kernel and safer replayable sessions** — Vibe-Trading now separates a generic

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 37704 --> 39937
    line [37890, 38000, 38056, 38110, 38164, 38227, 38314, 38387, 38442, 38489, 38542, 38612, 38648, 38699, 38740, 38924, 38992, 39077, 39182, 39310, 39397, 39486, 39564, 39620, 39707, 39751, 39751]
```

2026-11-08 37,890 → 2026-12-08 39,751（+1,861）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `f3d56c67d386` · [字段定义](../../DATASET.md)*
