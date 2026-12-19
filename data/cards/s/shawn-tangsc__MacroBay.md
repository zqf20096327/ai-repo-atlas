# shawn-tangsc/MacroBay

⭐ 157 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/shawn-tangsc/MacroBay) · 个人维护 · 中文 README

**多智能体加密投资情报台，带数据溯源与截止时间**

Electron 桌面应用，本地优先运行，不捆绑行情数据与 API key。内部由二十二个角色分工：十二个市场台（行情、日历、情绪、宏观、新闻、资金费率、持仓等）、六名写手与四个按需调用的辅助角色，另有调度与对外渠道角色。聚合十余个金融数据源，原始读数先落地本机存储并冻结为快照，再交由 AI 角色解读；每条结论分离事实、假设、条件、缺口与时间边界，数字可回溯到来源记录。通知可推送 Telegram、Slack、Discord、QQ、Lark。构建未签名，首发需手动确认打开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 22 个角色分工的多智能体协作（12 市场台 + 6 写手 + 4 辅助）
- 每条数字绑定来源记录与 asOf 截止时间，缺口单独报告
- 数据先落地本机、冻结快照后再分析
- 分析结果可推送 Telegram/Slack/Discord/QQ/Lark 多渠道

## 适用场景

- 加密交易者在一屏汇总行情、资金费率与宏观日历
- 追踪每个市场结论的来源与观察时间以便复核
- 市场新通过带出处的解读理解价格变动逻辑
- 将情报信号自动推送到自己的 IM 频道

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L28: MacroBay is a **multi-agent collaboration app for multiple investing verticals**. It starts with crypto,
> L31: What you see on the desk is not one model answering — it is twenty-two roles dividing the work: **twelve market
> L43: machine, and only then handed to an AI role to read. What cannot be computed or read is reported as a gap — so

## 星数曲线

```mermaid
xychart-beta
    title "shawn-tangsc/MacroBay 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 93 --> 161
    line [98, 103, 111, 118, 126, 139, 145, 153, 138, 140, 141, 139, 140, 141, 142, 143, 145, 148, 147, 149, 153, 154, 156, 156]
```

2026-11-20 98 → 2026-12-19 156（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `09bdd5931f8c` · [字段定义](../../DATASET.md)*
