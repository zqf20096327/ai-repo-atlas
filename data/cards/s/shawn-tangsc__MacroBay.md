# shawn-tangsc/MacroBay

⭐ 142 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/shawn-tangsc/MacroBay) · 个人维护 · 中文 README

**面向加密交易者的桌面行情仪表盘，AI 分析附来源与截止时间**

基于 Electron 的本地优先桌面应用，将永续资金费率与持仓、稳定币供应与 ETF 资金流、恐慌贪婪指数、跨资产走势和宏观日历汇总在一屏；内置 841 个经济指标代码与 524 条采集的发布事件。核心机制是可追溯：每个数字附来源记录与 asOf 截止时间，无法采集的数据被报告为明确缺口而非填充；AI 分析师读取本地快照生成解释并推送通知。当前为 alpha（0.4.6），macOS 为主平台，安装包未签名，Linux 无打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个数字附来源记录与截止时间，缺口明确报告而非填充
- 内置 841 个经济指标代码与 524 条发布事件（BLS/BEA/Fed 等）
- 本地优先：数据存于本地快照，无托管账户与内置密钥
- 通知可推送至 Telegram、Slack、Discord、QQ、Lark 多通道

## 适用场景

- 每天早晨约三分钟读完一份带出处的加密与宏观简报
- 追踪资金费率、稳定币供应与 ETF 资金流的变化并获 AI 解读
- 跟踪 FOMC、CPI 等宏观数据且保留修订历史

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L24: MacroBay is a desktop intelligence desk for crypto. One screen holds what actually moves the market —
> L22:  Local-first. No bundled market data, no bundled API keys, no hosted account. Not affiliated with any venue or data
> L33: use. It does two other things — it watches for the **changes that would move a call**, and it uses AI to

## 星数曲线

```mermaid
xychart-beta
    title "shawn-tangsc/MacroBay 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4 --> 166
    line [17, 47, 56, 63, 69, 72, 75, 81, 88, 93, 98, 103, 111, 118, 126, 139, 145, 153, 138, 140, 141, 139, 140, 141, 142, 142]
```

2026-11-08 17 → 2026-12-08 142（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `976d2e354764` · [字段定义](../../DATASET.md)*
