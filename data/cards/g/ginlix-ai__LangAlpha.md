# ginlix-ai/LangAlpha

⭐ 2,422 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护

**面向投资者的代理式交易研究工作台**

开源的代理式交易 harness：将投资研究组织为"论点—证据—信念"的循环，问题会拆分给并行分析师子代理，读取财报、拉取价格/期权/宏观数据并运行代码分析。每个论点对应一个持久化 workspace（文件、对话、代理笔记留存），支持定时与价格触发的自动化监控、DCF/可比公司等内置技能产出 Excel/PDF/HTML/仪表盘交付物，并提供 Sources 面板展示每轮调用的证据来源。订单经主机端权限管控的单一路径下达，接入四家券商（Robinhood、Interactive Brokers、moomoo、Webull），权限从只读到实盘由用户设置。提供托管 beta、桌面应用自托管、源码 Docker 部署与 Kubernetes 清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行分析师子代理拆分研究问题，可中途追加指令改向
- workspace 持久化文件/对话/代理笔记，会话间累积
- 定时任务与价格触发自动化，结果可推送 Slack/Discord/Telegram/飞书/iMessage
- 订单走主机端管控路径，权限在宿主侧强制执行

## 适用场景

- 围绕一个投资论点开展多轮累积式基本面研究
- 让代理定时盯盘并在价格异动时按模型假设汇报
- 生成 DCF 模型、 initiation report 等卖方风格交付物
- 在自设权限边界内让代理操作自己的券商账户

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  The harness for agentic trading.
> L5:  Open-source AI agents that research the market, build the thesis,
> L44: Ask a question and LangAlpha splits it across parallel analysts that read filings, pull prices, options and macro d

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2325 --> 2430
    line [2333, 2335, 2338, 2341, 2348, 2351, 2350, 2351, 2352, 2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389, 2391, 2393, 2408, 2411, 2420, 2421, 2422]
```

2026-11-21 2,333 → 2026-12-20 2,422（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `932c07a889bd` · [字段定义](../../DATASET.md)*
