# ginlix-ai/LangAlpha

⭐ 2,436 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护 · 中文 README

**面向投资交易的 AI agent 框架：研究、建模到下单**

为金融市场构建的 agentic trading 框架：用户提出问题后并行子 agent 读取财报、拉取价格/期权/宏观数据并在代码中计算，研究结论以 workspace 形式持久化，供后续会话复用；支持定时报告与价格触发的自动化、DCF/可比公司等内置投研技能输出 Excel/PDF/HTML 交付物，以及 live 图表标注。交易侧通过受控下单路径接入 Robinhood、Interactive Brokers、moomoo、Webull 四家券商，权限由主机侧强制执行。提供托管 beta、桌面应用自托管、源码 Docker 部署与 Kubernetes 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行子 agent 研究团队，可中途追加问题改向
- workspace 持久化论点、文件与 agent 笔记，跨会话累积
- 价格/日程触发自动化，结果可推送到 Slack/Discord/Telegram/飞书/iMessage
- 券商下单走单一受控路径，权限在主机侧强制，支持只读/模拟/实盘分级

## 适用场景

- 让 agent 团队并行研究一只股票并产出 initiation 报告
- 设置价格触发与每周假设检查的自动化盯盘
- 连接自己的券商账户，在设定权限内让 agent 代为下单
- 从已有研究构建可交互的投资仪表盘

## 场景标签

`金融量化` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The harness for agentic trading.
> L108: We are committed to making LangAlpha the best harness for agentic trading. Brokers now let AI agents trade real ac
> L141: **Self-host from source.** To change the code or run it on a server, all you need is Docker:

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2332 --> 2445
    line [2341, 2348, 2351, 2350, 2351, 2352, 2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389, 2391, 2393, 2408, 2411, 2420, 2421, 2422, 2424, 2427, 2430, 2436]
```

2026-11-25 2,341 → 2026-12-24 2,436（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e2c5aa05d547` · [字段定义](../../DATASET.md)*
