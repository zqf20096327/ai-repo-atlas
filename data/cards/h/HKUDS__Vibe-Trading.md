# HKUDS/Vibe-Trading

⭐ 43,376 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HKUDS/Vibe-Trading) · [官网](https://vibetrading.wiki/) · 组织维护 · 中文 README

**个人量化交易 Agent：研究、回测与模拟交易**

由 HKUDS 维护的交易 Agent 项目，通过 pip 安装后提供 Web/桌面界面与 CLI：对话式完成市场研究、策略回测、因子分析（Alpha Zoo）、模拟盘（Paper/Shadow 账户）与组合管理；支持多 Agent 协作研究（Desk）、事件规则触发的定时研究、Telegram/Discord/邮件通知，以及 API/MCP 接入。回测报告区分输入区间与净值曲线日期，日志含来源与版本 ID 以供核验。技术报告见 arXiv 2611.24845。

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

- 对话式研究与回测：回测各阶段在聊天中可视化跟踪
- Paper/Shadow 账户模拟盘，每日自动结算，不上真实订单
- Alpha Zoo 因子排名与含费用/滑点的回测 V2
- Desk 多 Agent 研究团队与共享 token 预算

## 适用场景

- 在聊天里让 Agent 跑策略回测并解读净值与回撤
- 用模拟盘验证交易日志式策略的后续表现
- 按回撤或外部事件自动触发研究任务
- 搭建多角色研究团队分析多空论据

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  One Command to Empower Your Agent with Comprehensive Trading Capabilities
> L103: - **2026-12-13** 📊 **Paper trading and shadow accounts** — Ask the agent to turn your trade journal into a strateg
> L105: - **2026-12-12** 🔬 **Desk preview for multi-agent research** — Start a study with `/desk run` and keep chatting wh

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Vibe-Trading 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 38479 --> 43821
    line [38924, 38992, 39077, 39182, 39310, 39397, 39486, 39564, 39620, 39707, 39751, 39796, 39895, 39943, 39962, 40005, 40050, 40088, 40105, 40188, 40245, 40541, 41012, 41646, 42334, 43080, 43376]
```

2026-11-26 38,924 → 2026-12-25 43,376（+4,452）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `3d91548e5f58` · [字段定义](../../DATASET.md)*
