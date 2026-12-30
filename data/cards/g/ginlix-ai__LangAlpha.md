# ginlix-ai/LangAlpha

⭐ 2,451 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护 · 中文 README

**给交易者的代理式投资研究框架：从研究到下单**

开源的代理式交易 harness：用户提出问题后由多个并行分析师子代理读取财报、拉取价格与宏观数据并运行代码，研究结果存入按论题组织的持久工作区；支持定时简报、价格触发自动化，产出 Excel 模型、PDF/HTML 报告与交互式仪表盘。代理在用户设定的权限内操作券商账户，订单经由宿主侧强制执行的受控路径，可接 Robinhood、Interactive Brokers、moomoo、Webull。提供托管 beta、桌面应用与 Docker/Kubernetes 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行子代理研究团队，运行中可随时追加指令重定向
- 按论题组织的持久工作区，跨会话保留文件、聊天与代理笔记
- 定时与价格触发的自动化，可投递到 Slack/Discord/Telegram/飞书/iMessage
- 宿主侧权限控制与单一受控下单路径，支持 4 家券商

## 适用场景

- 围绕一只股票做持续数周的论题跟踪与研究
- 生成卖方风格的 initiate coverage 报告与 DCF 模型
- 价格突破阈值时自动唤醒代理检查并通知我
- 在权限受控的前提下让代理代为下单

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The harness for agentic trading.
> L5:  Open-source AI agents that research the market, build the thesis,
> L133: **Use the model you already pay for.** Sign in with a Claude or ChatGPT subscription, use a coding plan from Kimi,

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2343 --> 2460
    line [2352, 2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389, 2391, 2393, 2408, 2411, 2420, 2421, 2422, 2424, 2427, 2430, 2436, 2439, 2447, 2450, 2451]
```

2026-12-01 2,352 → 2026-12-30 2,451（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bc5ebe1fc229` · [字段定义](../../DATASET.md)*
