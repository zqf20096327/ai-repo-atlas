# shawn-tangsc/MacroBay

⭐ 161 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/shawn-tangsc/MacroBay) · 个人维护 · 中文 README

**多智能体投资情报桌面应用：AI 角色分析加密行情并溯源**

面向投资场景的多智能体协作应用，首先覆盖加密市场。由 22 个角色分工：12 个市场台、6 个写手、4 个临时助手，另有调度与外发两个角色。集成十余个金融数据源，原始数据先落本地存储并冻结快照后再交给 AI 角色分析；每条结论携带来源记录与截止时间，无法计算的内容报告为缺口。通过 Telegram/Slack/Discord/QQ/飞书推送通知。Electron 桌面应用，本地优先，无内置行情数据与 API key。alpha 状态，构建未签名。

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

- 22 个分工角色协作：12 个市场台、6 个写手、4 个临时助手
- 每条数字溯源到来源记录与读取截止时间，缺口如实报告
- 数据先落本地存储、冻结快照后再交 AI 分析
- 通知支持 Telegram、Slack、Discord、QQ、飞书多通道

## 适用场景

- 一屏跟踪加密市场的资金费率、ETF 流向与宏观日历
- 要求每个结论都能回答出处和时效的投资研究
- 通过通知渠道接收带来源的情报信号与事件提醒

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L28: MacroBay is a **multi-agent collaboration app for multiple investing verticals**. It starts with crypto,
> L41: The analysis is computed locally rather than restating someone else's conclusion: rate expectations, option skew,
> L47: does another kind of thing — it watches for the **changes that would move a call**, and it uses AI to say what the

## 星数曲线

```mermaid
xychart-beta
    title "shawn-tangsc/MacroBay 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 123 --> 163
    line [126, 139, 145, 153, 138, 140, 141, 139, 140, 141, 142, 143, 145, 148, 147, 149, 153, 154, 156, 157, 159, 160]
```

2026-11-25 126 → 2026-12-24 160（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `dfedba211a30` · [字段定义](../../DATASET.md)*
