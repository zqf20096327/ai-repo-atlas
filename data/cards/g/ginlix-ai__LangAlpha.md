# ginlix-ai/LangAlpha

⭐ 2,453 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护 · 中文 README

**个人投资研究的 agentic 交易框架：研究、建模到下单**

面向个人投资者的 agentic 交易 harness：将投资论点保存在 workspace 中，多分析师子 agent 并行读取财报、价格、期权与宏观数据并运行代码计算；支持定时简报与价格触发器自动化，产出 Excel 模型、PDF/HTML 报告与交互式仪表盘等交付物，每轮回答附带来源面板供核查。订单经由主机侧强制执行的权限与审批路径到达券商，支持 Robinhood、Interactive Brokers、moomoo、Webull 四家券商连接。可托管使用（beta）或通过桌面应用、Docker、Kubernetes 自托管；Python 3.13+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多子 agent 并行研究，论点与文件持久化在 workspace
- 价格触发与定时任务的自动化盯盘
- 订单走主机侧强制权限路径，支持四家券商
- Sources 面板列出每轮引用的财报与数据调用

## 适用场景

- 围绕一只股票写论点并让 agent 持续跟踪更新
- 生成 DCF 模型、initiation report 等研究交付物
- 连接自己的券商账户，在权限内让 agent 执行交易

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  The harness for agentic trading.
> L5:  Open-source AI agents that research the market, build the thesis,
> L110: - **Limits that hold whatever the model does.** What each connection may do, which orders wait for your approval, 

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2345 --> 2462
    line [2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389, 2391, 2393, 2408, 2411, 2420, 2421, 2422, 2424, 2427, 2430, 2436, 2439, 2447, 2450, 2451, 2453]
```

2026-12-02 2,354 → 2026-12-31 2,453（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3ccc9414581e` · [字段定义](../../DATASET.md)*
